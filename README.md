# Task Tracker: GitOps repo

This repo is the **single source of truth** for what runs in the cluster. **Argo CD** watches it and makes the cluster match it.
The application code and CI pipeline live in [task-tracker](https://github.com/OmarKhafagy-git/task-tracker).

![Argo CD applications](docs/images/argocd-apps.png)

## What runs in the cluster

```mermaid
flowchart TB
    user["Browser<br/>https://tasks.local"] --> gw["Gateway (Envoy)<br/>TLS termination"]
    gw -->|"/api"| api["api<br/>Deployment"]
    gw -->|"/"| fe["frontend<br/>Deployment (nginx)"]
    api --> pg[("postgres<br/>StatefulSet + PVC")]

    ss["Sealed Secrets"] -.->|"decrypts → Secret db-credentials"| api
    cm["cert-manager"] -.->|"issues certificate tasks-tls"| gw

    prom["Prometheus"] -->|"scrapes /metrics"| api
    prom --> am["Alertmanager"]
    alloy["Alloy"] -->|"collects pod logs"| loki["Loki"]
    graf["Grafana"] --> prom
    graf --> loki
```

## Repo structure

```
argocd/                     Argo CD Applications ("install this, from here")
  task-tracker-dev.yaml       the app (this repo's Helm chart + dev values)
  sealed-secrets.yaml         Sealed Secrets controller
  cert-manager.yaml           cert-manager
  platform-issuers.yaml       the local CA and ClusterIssuer (platform/issuers)
  monitoring.yaml             kube-prometheus-stack (Prometheus, Grafana, Alertmanager)
  loki.yaml                   Loki (log storage)
  alloy.yaml                  Grafana Alloy (log collector)
charts/task-tracker/        Helm chart for the app
  templates/                  Deployments, StatefulSet, Services, SealedSecret,
                              Certificate, Gateway, HTTPRoute, ServiceMonitor,
                              PrometheusRule, dashboard ConfigMap
  dashboards/task-tracker.json  Grafana dashboard as code
environments/
  dev/values.yaml             dev settings (image tags are written by CI)
  prod/values.yaml            prod settings (3 API replicas, bigger limits/storage)
platform/issuers/           local CA → ClusterIssuer local-ca-issuer
```

The **chart** describes the app once. Each **environment** only overrides what's different.

## How deployments work

- CI in the app repo commits the new image tag to `environments/dev/values.yaml`.
- Argo CD detects the commit and syncs: **automated**, with **self-heal** (manual changes in the cluster are reverted) and **prune** (things deleted from Git are deleted from the cluster).
- **Rollback:** `git revert <commit>` and push. The cluster follows Git.

## Secrets: Sealed Secrets

Plain secrets never go into Git. The database password is encrypted with the cluster's public key, and only the controller inside the cluster can decrypt it:

```bash
echo -n 'NEW_PASSWORD' | kubeseal --raw \
  --namespace task-tracker --name db-credentials \
  --controller-name sealed-secrets-controller --controller-namespace kube-system
# put the output in environments/dev/values.yaml → database.sealedPassword
```

The controller's private key is backed up **outside Git**. Restore it before installing the controller on a new cluster, or old secrets can't be decrypted.

## HTTPS: cert-manager + Gateway API

- cert-manager creates a **local CA** (`platform/issuers/local-ca.yaml`) and issues the `tasks-tls` certificate for `tasks.local`.
- The **Gateway** terminates TLS on port 443. The **HTTPRoute** sends `/api` to the API and `/` to the frontend.

## Observability

| Piece | How it's set up (all from Git) |
|---|---|
| **Metrics** | The API exposes `/metrics`; a **ServiceMonitor** makes Prometheus scrape it every 15s |
| **Alerts** | A **PrometheusRule** in the chart (see the table below) |
| **Dashboard** | A ConfigMap labelled `grafana_dashboard: "1"`; Grafana's sidecar loads it automatically |
| **Logs** | **Alloy** reads every pod's logs and pushes them to **Loki**; you search them in Grafana with LogQL |

| Alert | Fires when |
|---|---|
| `TaskTrackerApiDown` | No API pod is up for 1 minute |
| `TaskTrackerHighErrorRate` | More than 5% of requests return 5xx for 5 minutes |
| `TaskTrackerSlowResponses` | p95 response time is above 0.5s for 10 minutes |
| `TaskTrackerPodRestarting` | A pod restarts more than twice in 10 minutes |

![Grafana dashboard](docs/images/grafana-dashboard.png)

![Logs in Loki](docs/images/loki-logs.png)

## Run it on a local cluster (kind)

```bash
# 1. Cluster + LoadBalancer support for kind
kind create cluster --name learn
docker run -d --name cloud-provider-kind --rm --network host \
  -v /var/run/docker.sock:/var/run/docker.sock \
  registry.k8s.io/cloud-provider-kind/cloud-controller-manager:v0.12.0

# 2. Argo CD
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 3. (If you have it) restore the Sealed Secrets key first
kubectl apply -f sealed-secrets-key-BACKUP.yaml

# 4. Everything else comes from Git
kubectl apply -f argocd/

# 5. Trust the local CA and point tasks.local at the Gateway
kubectl get secret local-ca -n cert-manager -o jsonpath='{.data.ca\.crt}' | base64 -d > local-ca.crt
#    import local-ca.crt as a trusted root CA, add "127.0.0.1 tasks.local" to your hosts file,
#    then find the Gateway's HTTPS port:
docker ps --format '{{.Names}}  {{.Ports}}' | grep -i envoy
```

## Problems I hit (and fixed)

- **HTTP → HTTPS redirect loop.** The HTTPRoute showed `Accepted`, but cloud-provider-kind doesn't support the redirect `scheme` (an *Extended* Gateway API feature), so it redirected to `http://` again. I made the redirect a chart option and turned it off in dev. Lesson: *Accepted ≠ working*; test the real behaviour.
- **Sealing the database password.** PostgreSQL only reads its password on first start, so I had to seal the **existing** password, not a new one, and delete the old plain Secret so the controller could take ownership of it.
- **Sealed Secrets chart moved.** The old chart repo returned 404. I moved to the new official location and pinned the chart version.
- **Monitoring found nothing at first.** kube-prometheus-stack only reads its own ServiceMonitors and rules by default. I set `serviceMonitorSelectorNilUsesHelmValues: false` and `ruleSelectorNilUsesHelmValues: false`.

## Limitations (it's a learning lab)

- It runs on **kind** on one machine; prod values exist but only dev is deployed.
- The HTTP → HTTPS redirect is off in dev (not supported by cloud-provider-kind).
- Alertmanager isn't connected to Slack or email yet; alerts show in the UI only.
- PostgreSQL runs as one pod; a real setup would use a managed database or an operator with backups.
