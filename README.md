# Online Bookstore — Containerization, Kubernetes Deployment & Monitoring (SSED ESE Set A)

## Project Overview

This repository contains the containerized, Kubernetes-deployed, and Prometheus/Grafana-monitored **Online Bookstore** full-stack application for the **SSED (AI316B) ESE Set A** examination.

- **Frontend:** React 18 + Vite 5 served by Nginx (`nginx:1.27-alpine`), proxying `/api/`, `/health`, and `/metrics` to the backend Kubernetes Service.
- **Backend:** Node.js 20 + Express REST API (`pg`, `cors`, `prom-client`) exposing `/health`, `/api/books`, `/api/orders`, and `/metrics`.
- **Database:** PostgreSQL 16 (`postgres:16-alpine`) backed by a Kubernetes `PersistentVolumeClaim` (`postgres-pvc`, `1Gi`) and auto-seeded on startup.
- **Monitoring & Alerting:** Prometheus (`v2.55.1`), `kube-state-metrics` (`v2.13.0`), kubelet cAdvisor metrics, and Grafana (`11.3.0`) with the **Online Bookstore Monitoring** dashboard and **Bookstore High HTTP 5xx Error Rate** alert rule.

---

## Architecture

```text
Browser (http://localhost:8081)
   │
   ▼  kubectl port-forward / NodePort (30080)
[frontend Pod (Nginx :80)] ──(/api/*, /health, /metrics)──► [backend Service (ClusterIP :3000)]
                                                                   │
                                                                   ▼  Service DNS: postgres.bookstore.svc.cluster.local:5432
                                                            [postgres Service (ClusterIP :5432)]
                                                                   │
                                                                   ▼
                                                            [postgres Pod + PVC (1Gi)]

[Prometheus (:9090)]
   ├── scrapes backend.bookstore.svc.cluster.local:3000/metrics
   ├── scrapes kubelet cAdvisor (/api/v1/nodes/<node>/proxy/metrics/cadvisor)
   └── scrapes kube-state-metrics.monitoring.svc.cluster.local:8080/metrics
         │
         ▼
[Grafana (:3000 -> localhost:3002)]
   ├── Dashboard: "Online Bookstore Monitoring"
   └── Alert Rule: "Bookstore High HTTP 5xx Error Rate"
```

---

## Prerequisites

- Docker Desktop / Docker Engine (`29.8.1` verified)
- Docker Hub account (`yuvraj180`)
- `kubectl` (`v1.38.0` verified)
- `minikube` (`v1.39.0` verified)

---

## Docker Images & Registry Links (Q1 Part A)

| Component | Image Name & Tags | Registry URL |
|---|---|---|
| **Backend** | `yuvraj180/bookstore-backend:1.0.0`, `:latest` | https://hub.docker.com/r/yuvraj180/bookstore-backend |
| **Frontend** | `yuvraj180/bookstore-frontend:1.0.0`, `:latest` | https://hub.docker.com/r/yuvraj180/bookstore-frontend |

### Build & Push Commands

```bash
docker build -t yuvraj180/bookstore-backend:1.0.0 -t yuvraj180/bookstore-backend:latest ./backend
docker build -t yuvraj180/bookstore-frontend:1.0.0 -t yuvraj180/bookstore-frontend:latest ./frontend

docker push yuvraj180/bookstore-backend:1.0.0
docker push yuvraj180/bookstore-backend:latest
docker push yuvraj180/bookstore-frontend:1.0.0
docker push yuvraj180/bookstore-frontend:latest
```

---

## Kubernetes Deployment Commands (Q1 Part B)

### 1. Start Minikube

```bash
minikube start --driver=docker --memory=3072 --cpus=2
```

*(If anonymous image pulls inside Minikube encounter Docker Hub `429 Too Many Requests` rate limits on a shared network, load the locally built/pulled images into Minikube using `minikube image load`.)*

```bash
minikube image load postgres:16-alpine
minikube image load yuvraj180/bookstore-backend:1.0.0
minikube image load yuvraj180/bookstore-frontend:1.0.0
```

### 2. Deploy the `bookstore` Stack

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml
kubectl apply -f k8s/02-secret.yaml
kubectl apply -f k8s/03-database-pvc.yaml
kubectl apply -f k8s/04-database.yaml
kubectl apply -f k8s/05-backend.yaml
kubectl apply -f k8s/06-frontend.yaml
kubectl apply -f k8s/07-ingress.yaml
```

### 3. Deploy Prometheus, `kube-state-metrics` & Grafana (Q2)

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

---

## Application & Monitoring URLs (with Port-Forward Commands)

Host ports `8081`, `9090`, and `3002` are used for local port-forwarding to avoid conflicts with existing local services on `3000` and `8080`.

| Service | Local URL | Port-Forward Command | NodePort |
|---|---|---|---|
| **Online Bookstore (Frontend)** | http://localhost:8081 | `kubectl port-forward -n bookstore svc/frontend 8081:80` | `30080` |
| **Backend API (Direct)** | http://localhost:3001 | `kubectl port-forward -n bookstore svc/backend 3001:3000` | ClusterIP |
| **Prometheus** | http://localhost:9090 | `kubectl port-forward -n monitoring svc/prometheus 9090:9090` | `30090` |
| **Grafana** | http://localhost:3002 | `kubectl port-forward -n monitoring svc/grafana 3002:3000` | `30300` |

- **Grafana Login:** `admin` / `admin`

---

## Verification Steps

```bash
# 1. Verify Kubernetes resources
kubectl get pods -n bookstore
kubectl get svc -n bookstore
kubectl get pvc -n bookstore

# 2. Verify Frontend & API endpoints (via Frontend Nginx proxy)
curl -i http://localhost:8081/
curl -s http://localhost:8081/api/books
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"bookIds":[1]}' http://localhost:8081/api/orders

# 3. Verify Backend health & Prometheus metrics
curl -s http://localhost:8081/health
curl -s http://localhost:8081/metrics | head -n 30
```

---

## PromQL Queries & Explanations (Q2 Part A)

1. **HTTP Request Rate**
   ```promql
   sum(rate(http_requests_total[5m]))
   ```
   Calculates the total per-second rate of HTTP requests across all routes, methods, and status codes over a 5-minute sliding window.
   - Observed output: `0.23690856034010283` req/s.

2. **HTTP Requests Grouped by Status Code**
   ```promql
   sum by (status_code) (http_requests_total)
   ```
   Aggregates cumulative HTTP request counts grouped by HTTP response `status_code` so `2xx`, `4xx`, and `5xx` totals can be tracked separately.
   - Observed output: `status_code="200"` -> `84`, `status_code="201"` -> `21`.

3. **Container CPU Usage in `bookstore` Namespace**
   ```promql
   sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
   ```
   Computes total CPU cores/second consumed by application containers in the `bookstore` namespace (excluding the pause `POD` container) using kubelet cAdvisor metrics.
   - Observed output: `0.005989447132887702` cores/s.

---

## Grafana Dashboard Import Instructions (Q2 Part B)

The dashboard JSON is exported at [monitoring/online-bookstore-monitoring-dashboard.json](file:///Users/yuvrajpatel/Desktop/ESE-SSED/monitoring/online-bookstore-monitoring-dashboard.json).

1. Open Grafana at `http://localhost:3002` (`admin` / `admin`).
2. Confirm the provisioned **Prometheus** datasource (`http://prometheus.monitoring.svc.cluster.local:9090`) is healthy.
3. Go to **Dashboards → New → Import**, upload `monitoring/online-bookstore-monitoring-dashboard.json`, and click **Import**.
4. Or import via API:
   ```bash
   python3 -c "import json; d=json.load(open('monitoring/online-bookstore-monitoring-dashboard.json')); print(json.dumps({'dashboard':d,'overwrite':True}))" \
     | curl -s -u admin:admin -X POST -H "Content-Type: application/json" -d @- http://localhost:3002/api/dashboards/db
   ```

Included panels in **Online Bookstore Monitoring**:
1. **HTTP Request Rate Over Time** (`sum(rate(http_requests_total[5m]))`)
2. **HTTP Requests Grouped by Status Code** (`sum by (status_code) (http_requests_total)`)
3. **Backend CPU Usage** (`sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container="backend"}[5m]))`)
4. **Backend Pod Availability & Readiness** (`kube_pod_status_ready` & `kube_deployment_status_replicas_available` from `kube-state-metrics`)

---

## Grafana Alert Configuration & Testing (Q2 Part C)

- **Rule Name:** `Bookstore High HTTP 5xx Error Rate`
- **Rule Export:** [monitoring/grafana-alert-rule.json](file:///Users/yuvrajpatel/Desktop/ESE-SSED/monitoring/grafana-alert-rule.json)
- **Evaluation Interval:** `30s` (group `bookstore-alerts`, folder `Bookstore`)
- **For Duration:** `2m` (2 consecutive minutes)
- **PromQL Error Rate (`A`):**
  ```promql
  ((sum(rate(http_requests_total{status_code=~"5.."}[5m])) or vector(0)) / clamp_min(sum(rate(http_requests_total[5m])), 0.001)) * 100
  ```
- **Minimum Traffic Guard (`B` & Math `E`):** `sum(rate(http_requests_total[5m]))` with condition `$C > 5 && $D > 0.01`, preventing false positives during zero/near-zero traffic.
- **Controlled Testing (without modifying backend source code):** Sending `POST /api/books` with `"price": "invalid"` triggers a genuine PostgreSQL numeric cast error (`500 Internal server error`) alongside normal `GET /api/books` (`200`) requests, transitioning the alert from `inactive` → `pending` → `firing`.

---

## Evidence Directory

All captured command outputs and API verification artifacts are stored in `evidence/`:

- [01-docker-images.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/01-docker-images.txt) — Built backend & frontend Docker images
- [02-docker-push.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/02-docker-push.txt) — Docker Hub push logs
- [03-k8s-pods.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/03-k8s-pods.txt) — `kubectl get pods -n bookstore -o wide`
- [04-k8s-services.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/04-k8s-services.txt) — `kubectl get svc -n bookstore`
- [05-k8s-pvc.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/05-k8s-pvc.txt) — `kubectl get pvc -n bookstore` (`Bound`)
- [06-frontend-html.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/06-frontend-html.txt) — Frontend HTTP 200 verification
- [07-books-catalogue.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/07-books-catalogue.txt) — `GET /api/books` seeded catalogue output
- [08-demo-order.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/08-demo-order.txt) — `POST /api/orders` demo order output
- [09-backend-health.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/09-backend-health.txt) — `GET /health` output
- [10-backend-metrics.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/10-backend-metrics.txt) — `GET /metrics` output
- [11-prometheus-targets.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/11-prometheus-targets.txt) — Prometheus targets (`UP`)
- [12-promql-query1.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/12-promql-query1.txt) — PromQL Query 1 output
- [13-promql-query2.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/13-promql-query2.txt) — PromQL Query 2 output
- [14-promql-query3.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/14-promql-query3.txt) — PromQL Query 3 output
- [15-grafana-dashboard-queries.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/15-grafana-dashboard-queries.txt) — Grafana datasource & 4-panel query verification
- [16-grafana-alert-config.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/16-grafana-alert-config.txt) — Grafana alert rule configuration
- [17-grafana-alert-status.txt](file:///Users/yuvrajpatel/Desktop/ESE-SSED/evidence/17-grafana-alert-status.txt) — Grafana alert rule evaluation status (`inactive` → `pending` → `firing`)

---

## Known Limitations / Environment Notes

- **Local Minikube & Docker Hub Rate Limit:** Anonymous containerd image pulls inside Minikube hit Docker Hub `429 Too Many Requests` on the shared network, so `imagePullPolicy: IfNotPresent` with `minikube image load` was used after pushing and verifying all images on Docker Hub.
- **Port Forwarding:** `kubectl port-forward` uses host ports `8081`, `9090`, and `3002` to avoid conflicting with existing local services on ports `3000` and `8080`.
- **Browser UI Screenshots:** Command-line and API evidence is captured in `evidence/`; visual browser screenshots of the Bookstore UI, Prometheus Targets/Graph, and Grafana Dashboard/Alerting can be captured from `http://localhost:8081`, `http://localhost:9090`, and `http://localhost:3002` for Moodle submission.
