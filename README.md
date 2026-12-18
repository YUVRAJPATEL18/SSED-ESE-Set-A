# Online Bookstore — Containerization, Kubernetes Deployment & Monitoring (SSED ESE Set A)

**Student:** Yuvraj Patel (`202401100300290`)  
**Subject:** SSED (AI316B) — ESE Set A  
**Repository:** https://github.com/YUVRAJPATEL18/SSED-ESE-Set-A  
**Original repository:** https://github.com/atindeRR/SSED-ESE-Set-A  
**Pull Request:** https://github.com/atindeRR/SSED-ESE-Set-A/pull/43 (**Open — not merged**)

## Project Overview

Full-stack **Online Bookstore** application containerized with Docker, deployed on Minikube Kubernetes, and monitored with Prometheus and Grafana for the SSED (AI316B) ESE Set A examination.

- **Frontend:** React 18 + Vite 5 static build served by Nginx (`nginx:1.27-alpine`), proxying `/api/`, `/health` and `/metrics` to the backend Kubernetes Service.
- **Backend:** Node.js 20 + Express REST API (`pg`, `cors`, `prom-client`) exposing `/health`, `/api/books`, `/api/orders` and `/metrics`.
- **Database:** PostgreSQL 16 (`postgres:16-alpine`) with a Kubernetes PVC (`postgres-pvc`, `1Gi`, `Bound`) and automatic seed data.
- **Monitoring & Alerting:** Prometheus (`v2.55.1`), `kube-state-metrics` (`v2.13.0`), kubelet cAdvisor and Grafana (`11.3.0`) with the **Online Bookstore Monitoring** dashboard (4 panels) and **Bookstore High HTTP 5xx Error Rate** alert rule (`> 5%` for `2m`, evaluated every `30s`, with `clamp_min` and traffic guard).

## Documentation

- [Project Report — PDF](documentation/PROJECT_DOCUMENTATION.pdf) — complete 32-page report with cover, table of contents, diagrams, 26 numbered figures, screenshots, troubleshooting, verification checklist and conclusion.
- [Project Report — Word](documentation/PROJECT_DOCUMENTATION.docx) — editable Word version.
- [Project Report — Markdown](documentation/PROJECT_DOCUMENTATION.md) — web-readable version with inline screenshots.
- [Viva Questions and Answers](documentation/VIVA_QUESTIONS.md) — 45 short Q&As covering Docker, Kubernetes, PostgreSQL PVC, Prometheus, PromQL, Grafana, dashboard panels, alerting and architecture.
- [Verification Checklist](documentation/VERIFICATION_CHECKLIST.md) — Q1 and Q2 requirements with marks and evidence mapping.
- [Architecture diagram](documentation/diagrams/architecture.png) and [application request flow](documentation/diagrams/request-flow.png).
- [Screenshots](documentation/screenshots/) — 24 genuine screenshots: GitHub, Docker Hub, terminal/Kubernetes verification, application/API, Prometheus targets and queries, Grafana datasource/dashboard/alert list.

## Architecture

```text
Browser (http://localhost:8081)
   |
   v  kubectl port-forward / NodePort (30080)
[Frontend Pod (Nginx :80)] --(/api/*, /health, /metrics)--> [backend Service (ClusterIP :3000)]
                                                                   |
                                                                   v  postgres.bookstore.svc.cluster.local:5432
                                                            [postgres Service (ClusterIP :5432)]
                                                                   |
                                                                   v
                                                            [postgres Pod + PVC (1Gi)]

[Prometheus (:9090)]
   |-- scrapes backend.bookstore.svc.cluster.local:3000/metrics
   |-- scrapes kubelet cAdvisor (/api/v1/nodes/minikube/proxy/metrics/cadvisor)
   |-- scrapes kube-state-metrics.monitoring.svc.cluster.local:8080/metrics
   `-- scrapes itself (localhost:9090)
         |
         v
[Grafana (:3000 -> localhost:3002)]
   |-- Datasource: Prometheus
   |-- Dashboard: "Online Bookstore Monitoring" (4 panels)
   `-- Alert rule: "Bookstore High HTTP 5xx Error Rate"
```

## Prerequisites

- Docker Desktop / Docker Engine (`29.8.1` verified)
- Docker Hub account: `yuvraj180`
- `kubectl` (`v1.38.0` verified)
- `minikube` (`v1.39.0` verified)

## Docker Images and Registry Links (Q1 Part A)

| Component | Image Name and Tags | Registry URL |
|---|---|---|
| **Backend** | `yuvraj180/bookstore-backend:1.0.0`, `:latest` | https://hub.docker.com/r/yuvraj180/bookstore-backend/tags |
| **Frontend** | `yuvraj180/bookstore-frontend:1.0.0`, `:latest` | https://hub.docker.com/r/yuvraj180/bookstore-frontend/tags |

### Build and Push Commands

```bash
docker build -t yuvraj180/bookstore-backend:1.0.0 -t yuvraj180/bookstore-backend:latest ./backend
docker build -t yuvraj180/bookstore-frontend:1.0.0 -t yuvraj180/bookstore-frontend:latest ./frontend

docker push yuvraj180/bookstore-backend:1.0.0
docker push yuvraj180/bookstore-backend:latest
docker push yuvraj180/bookstore-frontend:1.0.0
docker push yuvraj180/bookstore-frontend:latest
```

## Kubernetes Deployment Commands (Q1 Part B)

```bash
minikube start --driver=docker --memory=3072 --cpus=2

# If anonymous image pulls hit Docker Hub 429 rate limits on a shared network,
# load the verified images into Minikube (Deployments use imagePullPolicy: IfNotPresent):
minikube image load postgres:16-alpine
minikube image load yuvraj180/bookstore-backend:1.0.0
minikube image load yuvraj180/bookstore-frontend:1.0.0

kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml
kubectl apply -f k8s/02-secret.yaml
kubectl apply -f k8s/03-database-pvc.yaml
kubectl apply -f k8s/04-database.yaml
kubectl apply -f k8s/05-backend.yaml
kubectl apply -f k8s/06-frontend.yaml
kubectl apply -f k8s/07-ingress.yaml
```

### Monitoring Stack (Q2)

```bash
minikube image load prom/prometheus:v2.55.1
minikube image load grafana/grafana:11.3.0

kubectl apply -f monitoring/00-namespace.yaml
kubectl apply -f monitoring/01-prometheus-rbac.yaml
kubectl create configmap prometheus-config \
  --from-file=prometheus.yml=prometheus/prometheus.yml \
  -n monitoring --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f monitoring/02-prometheus.yaml
kubectl apply -f monitoring/03-kube-state-metrics.yaml
kubectl apply -f monitoring/04-grafana.yaml
```

## Local Access URLs

Host ports `8081`, `9090` and `3002` are used for `kubectl port-forward` to avoid conflicts with unrelated local services on `3000` and `8080`.

| Service | Local URL | Port-Forward Command | NodePort |
|---|---|---|---|
| **Online Bookstore (Frontend)** | http://localhost:8081 | `kubectl port-forward -n bookstore svc/frontend 8081:80` | `30080` |
| **Backend API (Direct)** | http://localhost:3001 | `kubectl port-forward -n bookstore svc/backend 3001:3000` | ClusterIP |
| **Prometheus** | http://localhost:9090 | `kubectl port-forward -n monitoring svc/prometheus 9090:9090` | `30090` |
| **Grafana** | http://localhost:3002 | `kubectl port-forward -n monitoring svc/grafana 3002:3000` | `30300` |

Grafana demo login for the local cluster is defined in `monitoring/04-grafana.yaml` (not repeated here).

## Verification Steps

```bash
# Kubernetes resources
kubectl get pods,svc,deployments,pvc -n bookstore -o wide
kubectl get ingress -n bookstore
kubectl get pods,svc,deployments -n monitoring -o wide

# Application and API checks
curl -i http://localhost:8081/
curl -s http://localhost:8081/api/books
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"bookIds":[1]}' http://localhost:8081/api/orders
curl -s http://localhost:8081/health
curl -s http://localhost:8081/metrics | grep http_requests_total
```

## PromQL Queries and Observed Results (Q2 Part A)

1. **HTTP Request Rate** — `sum(rate(http_requests_total[5m]))`  
   Total HTTP requests per second over a 5-minute window. Observed at screenshot capture: `0.44175428686472595` req/s (earlier evidence: `0.23690856034010283`).
2. **HTTP Status Counts** — `sum by (status_code) (http_requests_total)`  
   Cumulative requests grouped by HTTP status code. Observed: `200: 323`, `201: 6`, `304: 5` (earlier evidence: `200: 84`, `201: 21`).
3. **Bookstore Namespace CPU Usage** — `sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))`  
   Total CPU cores/second used by application containers in `bookstore`. Observed: `0.03134116012527403` cores/s (earlier evidence: `0.005989447132887702`).

Screenshots: [Query 1](documentation/screenshots/20-promql-http-request-rate.jpg), [Query 2](documentation/screenshots/21-promql-status-code-counts.jpg), [Query 3](documentation/screenshots/22-promql-bookstore-cpu-usage.jpg).

## Grafana Dashboard (Q2 Part B)

- Dashboard export: [monitoring/online-bookstore-monitoring-dashboard.json](monitoring/online-bookstore-monitoring-dashboard.json)
- Dashboard screenshot: [documentation/screenshots/24-grafana-dashboard.jpg](documentation/screenshots/24-grafana-dashboard.jpg)
- Panels:
  1. **HTTP Request Rate Over Time** — `sum(rate(http_requests_total[5m]))`
  2. **HTTP Requests Grouped by Status Code** — `sum by (status_code) (http_requests_total)`
  3. **Backend CPU Usage** — backend container and namespace-total CPU usage from cAdvisor metrics
  4. **Backend Pod Availability & Readiness** — `kube_pod_status_ready` and `kube_deployment_status_replicas_available` from kube-state-metrics

## Grafana Alert Rule (Q2 Part C)

- **Rule:** `Bookstore High HTTP 5xx Error Rate` (`monitoring/grafana-alert-rule.json`)
- **Folder / group:** `Bookstore` / `bookstore-alerts`
- **Evaluation interval:** `30s`; **pending period (`for`):** `2m`
- **Condition:** `$C > 5 && $D > 0.01` (5xx rate greater than 5% and total traffic greater than 0.01 req/s)
- **Error rate query:** `((sum(rate(http_requests_total{status_code=~"5.."}[5m])) or vector(0)) / clamp_min(sum(rate(http_requests_total[5m])), 0.001)) * 100`
- **Controlled test:** `POST /api/books` with `"price": "invalid"` triggers a genuine PostgreSQL numeric error and HTTP 500 response alongside normal `GET /api/books` (200) requests. No application code changes were needed.
- **Verified lifecycle:** inactive → pending → firing/Alerting → recovered/Normal (`evidence/16`, `evidence/17`, `evidence/18`; Normal state screenshot: [documentation/screenshots/25-grafana-alert-rules-normal.jpg](documentation/screenshots/25-grafana-alert-rules-normal.jpg)).

## Evidence Directory

All captured command outputs and API verification artifacts are stored in `evidence/`:

- [01-docker-images.txt](evidence/01-docker-images.txt) — Built backend and frontend Docker images
- [02-docker-push.txt](evidence/02-docker-push.txt) — Docker Hub push logs
- [03-k8s-pods.txt](evidence/03-k8s-pods.txt) — `kubectl get pods -n bookstore -o wide`
- [04-k8s-services.txt](evidence/04-k8s-services.txt) — `kubectl get svc -n bookstore`
- [05-k8s-pvc.txt](evidence/05-k8s-pvc.txt) — `kubectl get pvc -n bookstore` (`Bound`)
- [06-frontend-html.txt](evidence/06-frontend-html.txt) — Frontend HTTP 200 verification
- [07-books-catalogue.txt](evidence/07-books-catalogue.txt) — `GET /api/books` seeded catalogue output
- [08-demo-order.txt](evidence/08-demo-order.txt) — `POST /api/orders` demo order output
- [09-backend-health.txt](evidence/09-backend-health.txt) — `GET /health` output
- [10-backend-metrics.txt](evidence/10-backend-metrics.txt) — `GET /metrics` output
- [11-prometheus-targets.txt](evidence/11-prometheus-targets.txt) — Prometheus targets (all UP)
- [12-promql-query1.txt](evidence/12-promql-query1.txt) — PromQL Query 1 output
- [13-promql-query2.txt](evidence/13-promql-query2.txt) — PromQL Query 2 output
- [14-promql-query3.txt](evidence/14-promql-query3.txt) — PromQL Query 3 output
- [15-grafana-dashboard-queries.txt](evidence/15-grafana-dashboard-queries.txt) — Grafana datasource and 4-panel query verification
- [16-grafana-alert-config.txt](evidence/16-grafana-alert-config.txt) — Grafana alert rule configuration
- [17-grafana-alert-status.txt](evidence/17-grafana-alert-status.txt) — Grafana alert rule status (`inactive` → `pending` → `firing`)
- [18-grafana-alert-recovery.txt](evidence/18-grafana-alert-recovery.txt) — Grafana alert recovery to `inactive` / `Normal`

## Known Environment Notes and Troubleshooting

- **Docker Hub 429 rate limit:** Anonymous pulls inside Minikube hit Docker Hub `429 Too Many Requests` on the shared network. The verified images were loaded with `minikube image load`, and Deployments use `imagePullPolicy: IfNotPresent`.
- **Frontend API URL:** `frontend/src/main.jsx` uses relative API paths (`VITE_API_URL ?? ''`) so Nginx proxies `/api/`, `/health` and `/metrics` to `backend:3000` instead of calling `localhost:3000` from the browser.
- **Port conflicts:** Host ports `3000` and `8080` were already in use by unrelated applications, so local port-forwards use `8081`, `9090` and `3002`.
- **Alert NoData and division by zero:** The alert uses `(sum(rate(...)) or vector(0))`, `clamp_min(..., 0.001)` and the `$D > 0.01` minimum-traffic guard to avoid missing series and false positives at near-zero traffic.
- **Screenshots:** Genuine screenshots are stored in `documentation/screenshots/` and embedded in the PDF/DOCX report. The full troubleshooting table with genuinely encountered problems and solutions is in Section 16 of the report.

## Submission Status

- Q1 (50 marks) and Q2 (50 marks) requirements implemented and verified.
- All code, manifests, monitoring configuration, evidence and documentation are committed to `main`.
- Pull Request #43 to `atindeRR/SSED-ESE-Set-A` is **Open** and was not merged.
