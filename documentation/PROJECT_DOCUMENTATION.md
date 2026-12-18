# SSED (AI316B) ESE Set A - Project Documentation

## Online Bookstore - Containerization, Kubernetes Deployment, Monitoring & Alerting

| Field | Details |
|---|---|
| **Student Name** | Yuvraj Patel |
| **Student ID** | 202401100300290 |
| **Subject** | SSED (AI316B) - ESE Set A (End Semester Examination) |
| **Project** | Online Bookstore |
| **Operating System** | macOS |
| **GitHub Username** | YUVRAJPATEL18 |
| **Docker Hub Username** | yuvraj180 |
| **Repository** | https://github.com/YUVRAJPATEL18/SSED-ESE-Set-A |
| **Original Repository** | https://github.com/atindeRR/SSED-ESE-Set-A |
| **Pull Request** | https://github.com/atindeRR/SSED-ESE-Set-A/pull/43 (Open, not merged) |
| **Date** | 18 December 2026 |

> Complete report files: [PROJECT_DOCUMENTATION.pdf](PROJECT_DOCUMENTATION.pdf) and [PROJECT_DOCUMENTATION.docx](PROJECT_DOCUMENTATION.docx).

## Table of Contents

- [1. Project Introduction and Objectives](#1-project-introduction-and-objectives)
  - 1.1 Project Objectives
  - 1.2 Scope and Result Summary
- [2. Original Examination Requirements and Marking Scheme](#2-original-examination-requirements-and-marking-scheme)
- [3. Technology Stack](#3-technology-stack)
- [4. System Architecture](#4-system-architecture)
  - 4.1 Component Responsibilities
- [5. Application Request Flow](#5-application-request-flow)
  - 5.1 API Endpoints
- [6. Docker Containerization and Dockerfile Explanations](#6-docker-containerization-and-dockerfile-explanations)
  - 6.1 Backend Dockerfile (`backend/Dockerfile`)
  - 6.2 Frontend Multi-Stage Dockerfile (`frontend/Dockerfile`)
  - 6.3 Build, Tag and Push Commands
- [7. Docker Hub Image Verification](#7-docker-hub-image-verification)
- [8. Kubernetes Architecture and Deployment](#8-kubernetes-architecture-and-deployment)
  - 8.1 Deployment Summary
- [9. Namespace, ConfigMap, Secret, PVC, Services, Deployments, Ingress and Health Probes](#9-namespace-configmap-secret-pvc-services-deployments-ingress-and-health-probes)
  - 9.1 Namespace and Configuration
  - 9.2 Persistent Storage
  - 9.3 Services, Ingress and Networking
  - 9.4 Resource Requests, Limits and Probes
- [10. Application and API Verification](#10-application-and-api-verification)
  - 10.1 Verified API and HTTP Summary
- [11. Prometheus Configuration and Scrape Targets](#11-prometheus-configuration-and-scrape-targets)
- [12. PromQL Queries, Actual Results and Interpretations](#12-promql-queries-actual-results-and-interpretations)
  - Query 1 - HTTP Request Rate
  - Query 2 - HTTP Status Counts
  - Query 3 - Bookstore Namespace CPU Usage
- [13. Grafana Dashboard and Panel Explanations](#13-grafana-dashboard-and-panel-explanations)
  - 13.1 Explanation of the Four Panels
- [14. Grafana Alert Configuration and Alert Transition Evidence](#14-grafana-alert-configuration-and-alert-transition-evidence)
  - 14.1 Alert Rule Definition
  - 14.2 Controlled Error Test and State Transitions
- [15. GitHub Repository and Pull Request Details](#15-github-repository-and-pull-request-details)
- [16. Troubleshooting: Real Problems and Solutions](#16-troubleshooting-real-problems-and-solutions)
- [17. Examination Requirement Verification Checklist](#17-examination-requirement-verification-checklist)
- [18. Conclusion and Final Project Status](#18-conclusion-and-final-project-status)
  - 18.1 Key Links
  - 18.2 Security and Cleanup Notes

## 1. Project Introduction and Objectives

This report documents the complete implementation, deployment, verification and monitoring of an **Online Bookstore** three-tier web application for the **SSED (AI316B) ESE Set A** examination. The application is containerized with Docker, deployed on a local Kubernetes cluster using Minikube, exposed through Services and Ingress, and monitored with Prometheus and Grafana including an alert rule for a high HTTP 5xx error rate.

### 1.1 Project Objectives

- Containerize the Node.js/Express backend and the React/Vite frontend with production-quality Dockerfiles. The frontend uses a multi-stage build (Node build stage followed by an Nginx runtime stage).
- Tag the images as `1.0.0` and `latest`, push them to Docker Hub under the `yuvraj180` account, and verify the tags in the registry.
- Deploy PostgreSQL 16, the backend and the frontend to Kubernetes namespace `bookstore` using Deployments, Services, a ConfigMap, a Secret, a PersistentVolumeClaim, an Ingress, resource requests/limits and health probes.
- Verify end-to-end application behaviour: homepage, book catalogue, demo order (HTTP 201), backend `/health` and Prometheus `/metrics` endpoints.
- Deploy Prometheus, kube-state-metrics and Grafana in namespace `monitoring`, verify all scrape targets are UP, execute three required PromQL queries, build a four-panel dashboard, and configure a working Grafana alert rule with a demonstrated Normal -> Pending -> Firing -> Normal lifecycle.
- Publish all code, manifests, evidence and documentation to GitHub, and open a Pull Request to the original repository without merging it.

### 1.2 Scope and Result Summary

All Q1 (50 marks) and Q2 (50 marks) requirements were implemented and verified. The live cluster state, API responses, Prometheus query results, Grafana dashboard data and alert transitions were captured from the running environment. Genuine screenshots and command output evidence are included in the relevant sections of this report.

> **Note:** Final status: implementation complete, deployed, verified and documented. The Pull Request #43 to the original repository is open and was not merged.

## 2. Original Examination Requirements and Marking Scheme

The original examination asked for two parts: Q1 for Docker containerization and Kubernetes deployment, and Q2 for metrics, monitoring, dashboarding and alerting. The table below maps each requirement to its marks and to the verified deliverable in this repository.

| Part / Requirement | Marks | Verified Deliverable and Evidence |
|---|---|---|
| Q1: Frontend Dockerfile (multi-stage) and backend Dockerfile | 6 | `frontend/Dockerfile`, `backend/Dockerfile`, `evidence/01-docker-images.txt` |
| Q1: Image tagging and push to Docker Hub | 4 | `yuvraj180/bookstore-frontend:1.0.0/:latest`, `yuvraj180/bookstore-backend:1.0.0/:latest`, `evidence/02-docker-push.txt` |
| Q1: Namespace, Deployments and Services for the three-tier app | 10 | `k8s/00-namespace.yaml`, `k8s/04`-`k8s/06`, `evidence/03-k8s-pods.txt`, `evidence/04-k8s-services.txt` |
| Q1: ConfigMap and Secret usage | 4 | `k8s/01-configmap.yaml`, `k8s/02-secret.yaml`, pods consume them with `configMapKeyRef` and `secretKeyRef` |
| Q1: PostgreSQL PersistentVolumeClaim | 4 | `k8s/03-database-pvc.yaml`, `postgres-pvc` (1Gi, Bound), `evidence/05-k8s-pvc.txt` |
| Q1: Ingress / NodePort and end-to-end connectivity | 4 | `k8s/06-frontend.yaml` (NodePort 30080), `k8s/07-ingress.yaml`, `evidence/06`-`08` |
| Q1: Resource requests/limits and liveness/readiness probes | 4 | `k8s/05-backend.yaml`, `k8s/06-frontend.yaml`; `/health` probes verified |
| Q1: Demonstration and deployment evidence | 4 | `evidence/01`-`10` and screenshots in this report |
| Q1: Documentation and submission quality | 4 | `README.md`, this report, `VIVA_QUESTIONS.md`, `VERIFICATION_CHECKLIST.md`, GitHub PR #43 |
| Q2: Backend `/metrics` endpoint with prom-client instrumentation | 6 | `backend/src/server.js` (`collectDefaultMetrics` + `http_requests_total` counter), `evidence/10` |
| Q2: Prometheus configuration and UP target verification | 6 | `prometheus/prometheus.yml`, `monitoring/02-prometheus.yaml`, `evidence/11` |
| Q2: Three PromQL queries executed and interpreted | 8 | `evidence/12`-`14` and Section 12 of this report |
| Q2: Grafana Prometheus datasource and four-panel dashboard | 15 | `monitoring/online-bookstore-monitoring-dashboard.json`, `evidence/15`, Section 13 |
| Q2: Grafana alert rule and state-transition demonstration | 10 | `monitoring/grafana-alert-rule.json`, `evidence/16`-`18`, Section 14 |
| Q2: Documentation and monitoring evidence | 5 | `README.md`, this report, `evidence/11`-`18` |

**Total marks mapped: 100.** Every requirement is supported by configuration files in the repository, command/API evidence files in `evidence/`, and genuine screenshots in `documentation/screenshots/`.

## 3. Technology Stack

| Layer | Technology and Version | Role in the Project |
|---|---|---|
| Frontend | React 18.3.1, Vite 5.4.11, Nginx 1.27 Alpine | Single-page bookstore UI; static bundle served by Nginx; reverse proxy for `/api/`, `/health` and `/metrics` |
| Backend | Node.js 20 Alpine, Express 4.21.2, pg 8.13.1, cors 2.8.5, prom-client 15.1.3 | REST API for books and demo orders; PostgreSQL connection pool; Prometheus metrics instrumentation |
| Database | PostgreSQL 16 Alpine | Stores the `books` table; auto-seeded with two books on first start; data stored on a Kubernetes PVC |
| Container runtime | Docker 29.8.1 | Builds, tags and pushes application images; local images are loaded into Minikube to avoid registry rate limits |
| Container registry | Docker Hub (`yuvraj180`) | Public registry hosting `bookstore-frontend` and `bookstore-backend` images with tags `1.0.0` and `latest` |
| Orchestration | Minikube v1.39.0 (Docker driver), Kubernetes v1.37.0, kubectl v1.38.0 | Local single-node cluster hosting namespaces `bookstore` and `monitoring` |
| Monitoring | Prometheus v2.55.1, kube-state-metrics v2.13.0, kubelet cAdvisor | Scrapes application and Kubernetes metrics every 15 seconds; stores and evaluates PromQL queries |
| Visualisation & alerting | Grafana 11.3.0 | Prometheus datasource, four-panel Online Bookstore Monitoring dashboard, 5xx alert rule and state transitions |
| Source control | Git, GitHub | Feature commits on `main`, forked repository, open Pull Request #43 to the original repository |
| Operating system | macOS | Development and demonstration host; port-forwards expose local URLs |

## 4. System Architecture

The system follows a three-tier architecture. The React frontend is served by Nginx inside a Pod. Nginx proxies API calls to the backend ClusterIP Service, and the backend communicates with PostgreSQL through the `postgres` Service and its persistent volume. Prometheus scrapes the backend metrics endpoint, the Kubernetes node cAdvisor endpoint and kube-state-metrics. Grafana reads Prometheus and evaluates the alert rule.

![Figure 1: Complete system architecture of the Online Bookstore on Minikube](diagrams/architecture.png)

**Figure 1: Complete system architecture of the Online Bookstore on Minikube**

*The diagram shows the browser, Docker Hub images, the `bookstore` namespace (Ingress, frontend, backend, PostgreSQL with PVC, ConfigMap and Secret) and the `monitoring` namespace (Prometheus, kube-state-metrics, kubelet cAdvisor and Grafana). It verifies how traffic and metrics flow between all components.*

### 4.1 Component Responsibilities

- **Ingress / frontend Service:** exposes the UI through NodePort `30080` (Ingress host `bookstore.local`) and through the local port-forward `http://localhost:8081`.
- **Frontend Pod:** Nginx serves the built React assets and proxies `/api/`, `/health` and `/metrics` to `http://backend:3000`.
- **Backend Pod:** Express provides `GET /api/books`, `POST /api/books`, `POST /api/orders`, `GET /health` and `GET /metrics`. It reads database settings from the ConfigMap and Secret.
- **PostgreSQL Pod + PVC:** PostgreSQL 16 stores the catalogue in `postgres-pvc` mounted at `/var/lib/postgresql/data` with `PGDATA=/var/lib/postgresql/data/pgdata`.
- **Monitoring stack:** Prometheus scrapes four targets; Grafana displays the dashboard and evaluates the 5xx alert rule.

## 5. Application Request Flow

The request flow below explains what happens from a user click in the browser to a PostgreSQL query and back, and how monitoring observes the same requests.

![Figure 2: Application request flow from browser to PostgreSQL, with monitoring and alert evaluation](diagrams/request-flow.png)

**Figure 2: Application request flow from browser to PostgreSQL, with monitoring and alert evaluation**

*The flow has seven numbered steps through the frontend Service, Nginx Pod, backend Service, Express Pod, PostgreSQL Service and PostgreSQL Pod with the PVC. The bottom row shows how Prometheus scrapes targets and how Grafana uses those metrics for the dashboard and the 5xx alert rule.*

### 5.1 API Endpoints

| Endpoint | Method | Purpose | Verified Response |
|---|---|---|---|
| / | GET | Serve React application through Nginx | HTTP 200 OK, HTML loads React bundle |
| /api/books | GET | List all books from PostgreSQL | JSON array with two seeded books |
| /api/orders | POST | Accept a demo order and return a generated order ID | HTTP 201 Created with `message`, `bookIds`, `orderId` |
| /health | GET | Liveness and readiness probe endpoint | `{"status":"ok"}` |
| /metrics | GET | Prometheus metrics in text exposition format | Process/Node.js metrics and `http_requests_total` |
| /api/books | POST | Add a book (also used to create a controlled 500 error for alert testing) | HTTP 201 for valid data; HTTP 500 for invalid numeric price |

A typical request sends `GET /api/books` as a relative URL from the React app. Nginx forwards it to the `backend` Service on port `3000`, the backend queries PostgreSQL using `DATABASE_URL` (built from the ConfigMap and Secret), and returns the rows. The metrics middleware increments `http_requests_total{method,route,status_code}` when each response finishes.

## 6. Docker Containerization and Dockerfile Explanations

### 6.1 Backend Dockerfile (`backend/Dockerfile`)

The backend image uses `node:20-alpine` as the base image. Dependency manifests are copied first so Docker can cache the dependency layer. Production dependencies are installed with `npm install --omit=dev` and the npm cache is cleaned. The application source is copied next, and the container runs as the non-root `node` user. Configuration such as `DATABASE_URL` and `PORT` is injected at runtime by Kubernetes.

```bash
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev && npm cache clean --force
COPY . .
ENV NODE_ENV=production
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
```

### 6.2 Frontend Multi-Stage Dockerfile (`frontend/Dockerfile`)

The frontend uses a two-stage build. **Stage 1 (builder)** uses `node:20-alpine` to install dependencies and run `npm run build`, producing the static Vite bundle in `/app/dist`. **Stage 2 (runtime)** uses `nginx:1.27-alpine` and copies only the built static files and `frontend/nginx.conf` into the Nginx web root. Node.js, source code and `node_modules` are not included in the final image, which keeps the runtime image small and reduces the attack surface.

```bash
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
```

### 6.3 Build, Tag and Push Commands

```bash
# Build
 docker build -t yuvraj180/bookstore-backend:1.0.0 -t yuvraj180/bookstore-backend:latest ./backend
 docker build -t yuvraj180/bookstore-frontend:1.0.0 -t yuvraj180/bookstore-frontend:latest ./frontend

# Push
 docker push yuvraj180/bookstore-backend:1.0.0
 docker push yuvraj180/bookstore-backend:latest
 docker push yuvraj180/bookstore-frontend:1.0.0
 docker push yuvraj180/bookstore-frontend:latest
```

Both images were built locally and pushed to Docker Hub. The `.dockerignore` files exclude `node_modules`, `.env` and build artifacts from the build context. Local image verification is shown below.

![Figure 3: Local Docker images built for the Online Bookstore](screenshots/06-terminal-docker-images.jpg)

**Figure 3: Local Docker images built for the Online Bookstore**

*The command `docker images | grep -E "REPOSITORY|bookstore"` lists `yuvraj180/bookstore-backend:1.0.0`, `:latest`, `yuvraj180/bookstore-frontend:1.0.0` and `:latest`, confirming that both images exist with the required tags. It verifies Q1 image build and tagging.*

| Image | Tags | Local disk / content size | Docker Hub compressed size (linux/arm64) | Docker Hub URL |
|---|---|---|---|---|
| yuvraj180/bookstore-backend | 1.0.0, latest | 207 MB / 51.1 MB | 48.73 MB | https://hub.docker.com/r/yuvraj180/bookstore-backend |
| yuvraj180/bookstore-frontend | 1.0.0, latest | 76.1 MB / 21.9 MB | 20.84 MB | https://hub.docker.com/r/yuvraj180/bookstore-frontend |

## 7. Docker Hub Image Verification

The images were pushed to Docker Hub under the account `yuvraj180`. The repository tag pages were opened in the browser to verify that both required tags exist and point to the pushed images.

![Figure 4: Docker Hub tag page for yuvraj180/bookstore-frontend](screenshots/04-dockerhub-frontend-tags.jpg)

**Figure 4: Docker Hub tag page for yuvraj180/bookstore-frontend**

*The page shows the tags `latest` and `1.0.0` for `yuvraj180/bookstore-frontend`, with image digests, OS/architecture and compressed sizes. It verifies that the multi-stage frontend image is available in the registry.*

![Figure 5: Docker Hub tag page for yuvraj180/bookstore-backend](screenshots/05-dockerhub-backend-tags.jpg)

**Figure 5: Docker Hub tag page for yuvraj180/bookstore-backend**

*The page shows the tags `latest` and `1.0.0` for `yuvraj180/bookstore-backend`, with digest, linux/arm64 platform and compressed size. It verifies the backend image is available in the registry.*

Registry links: [bookstore-frontend tags](https://hub.docker.com/r/yuvraj180/bookstore-frontend/tags) and [bookstore-backend tags](https://hub.docker.com/r/yuvraj180/bookstore-backend/tags).

## 8. Kubernetes Architecture and Deployment

The cluster is a single-node Minikube cluster using the Docker driver. The application is deployed in a dedicated `bookstore` namespace, and monitoring components run in a separate `monitoring` namespace. The manifests are applied in order: namespace, ConfigMap and Secret, PVC, PostgreSQL, backend, frontend, Ingress, then the monitoring resources.

```bash
minikube start --driver=docker --memory=3072 --cpus=2

 kubectl apply -f k8s/00-namespace.yaml
 kubectl apply -f k8s/01-configmap.yaml
 kubectl apply -f k8s/02-secret.yaml
 kubectl apply -f k8s/03-database-pvc.yaml
 kubectl apply -f k8s/04-database.yaml
 kubectl apply -f k8s/05-backend.yaml
 kubectl apply -f k8s/06-frontend.yaml
 kubectl apply -f k8s/07-ingress.yaml
```

![Figure 6: Minikube cluster status](screenshots/07-terminal-minikube-status.jpg)

**Figure 6: Minikube cluster status**

*`minikube status` reports the control plane host, kubelet and apiserver as Running and kubeconfig as Configured. It verifies the Kubernetes cluster is ready for the deployment.*

![Figure 7: Kubernetes node readiness](screenshots/08-terminal-kubectl-nodes.jpg)

**Figure 7: Kubernetes node readiness**

*`kubectl get nodes -o wide` shows the single Minikube node in Ready state with the control-plane role, internal IP and container runtime. It verifies the node is healthy.*

![Figure 8: Bookstore namespace pods, Services, Deployments and PVC](screenshots/09-terminal-bookstore-resources.jpg)

**Figure 8: Bookstore namespace pods, Services, Deployments and PVC**

*All three pods (`backend`, `frontend`, `postgres`) are 1/1 Running. Services `backend` and `postgres` are ClusterIP and `frontend` is NodePort `80:30080`. All three Deployments are available, and `postgres-pvc` is Bound with 1Gi capacity.*

![Figure 9: Monitoring namespace pods, Services and Deployments](screenshots/10-terminal-monitoring-resources.jpg)

**Figure 9: Monitoring namespace pods, Services and Deployments**

*Grafana, kube-state-metrics and Prometheus pods are 1/1 Running and their Deployments are available. Prometheus is exposed through NodePort `30090` and Grafana through NodePort `30300`.*

### 8.1 Deployment Summary

| Resource | Name | Key Details | Status |
|---|---|---|---|
| Namespace | bookstore | Application namespace | Active |
| Deployment | postgres | postgres:16-alpine, 1 replica, Recreate strategy, PVC mounted | 1/1 Available |
| Deployment | backend | yuvraj180/bookstore-backend:1.0.0, 1 replica, `imagePullPolicy: IfNotPresent` | 1/1 Available |
| Deployment | frontend | yuvraj180/bookstore-frontend:1.0.0, 1 replica, `imagePullPolicy: IfNotPresent` | 1/1 Available |
| Service | postgres | ClusterIP, port 5432, selector app=postgres | 10.100.5.130 |
| Service | backend | ClusterIP, port 3000, selector app=backend | 10.108.14.162 |
| Service | frontend | NodePort 80 -> 30080, selector app=frontend | 10.97.231.67 |
| PVC | postgres-pvc | 1Gi, ReadWriteOnce, StorageClass standard | Bound |
| Ingress | bookstore-ingress | Class nginx, host bookstore.local -> frontend:80 | Created |
| Namespace | monitoring | Prometheus, kube-state-metrics, Grafana | Active |

## 9. Namespace, ConfigMap, Secret, PVC, Services, Deployments, Ingress and Health Probes

### 9.1 Namespace and Configuration

The `bookstore` namespace isolates all application objects. The ConfigMap `bookstore-config` stores non-sensitive settings (`DB_HOST=postgres.bookstore.svc.cluster.local`, `DB_PORT=5432`, `DB_NAME=bookstore`, `PORT=3000`). The Opaque Secret `bookstore-secret` stores `POSTGRES_USER` and `POSTGRES_PASSWORD`; values are injected into pods using `secretKeyRef` and are not reproduced in this report.

![Figure 10: ConfigMap and Secret in the bookstore namespace](screenshots/12-terminal-configmap-secret.jpg)

**Figure 10: ConfigMap and Secret in the bookstore namespace**

*`kubectl get configmap,secret -n bookstore` lists `bookstore-config` with four data keys and `bookstore-secret` of type Opaque with two data keys. It verifies that configuration and credentials are separated appropriately.*

### 9.2 Persistent Storage

PostgreSQL stores its database files on the PVC `postgres-pvc` (1Gi, ReadWriteOnce). The volume is mounted at `/var/lib/postgresql/data`, and `PGDATA` is set to the subdirectory `/var/lib/postgresql/data/pgdata` so that `initdb` works on a volume that may contain a `lost+found` directory. The PVC status is Bound, so the seeded `books` table survives pod restarts.

```bash
kubectl get pvc -n bookstore
# NAME           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS
# postgres-pvc   Bound    pvc-54d703fb-36f6-4f38-a998-63daedd9eab4   1Gi        RWO            standard
```

### 9.3 Services, Ingress and Networking

- **postgres Service (ClusterIP :5432):** internal database access through DNS name `postgres.bookstore.svc.cluster.local`.
- **backend Service (ClusterIP :3000):** internal API access; Nginx proxies requests to `http://backend:3000`.
- **frontend Service (NodePort :30080):** external access to Nginx on port 80; locally accessed through `kubectl port-forward -n bookstore svc/frontend 8081:80` to avoid conflicts with existing host ports.
- **Ingress `bookstore-ingress`:** class `nginx`, host `bookstore.local`, path `/` to `frontend:80`, with `nginx.ingress.kubernetes.io/proxy-body-size: "10m"`.

![Figure 11: Kubernetes Ingress for the bookstore](screenshots/11-terminal-ingress.jpg)

**Figure 11: Kubernetes Ingress for the bookstore**

*`kubectl get ingress -n bookstore` shows `bookstore-ingress` of class nginx with host `bookstore.local` and port 80. It verifies the Ingress resource required by Q1.*

### 9.4 Resource Requests, Limits and Probes

| Container | CPU request / limit | Memory request / limit | Readiness probe | Liveness probe |
|---|---|---|---|---|
| backend | 100m / 300m | 128Mi / 256Mi | HTTP GET /health:3000, delay 5s, period 5s | HTTP GET /health:3000, delay 15s, period 10s |
| frontend | 50m / 200m | 64Mi / 128Mi | HTTP GET /:80, delay 5s, period 5s | HTTP GET /:80, delay 15s, period 10s |

Requests reserve a minimum amount of CPU and memory for scheduling; limits prevent a container from consuming more than its share and affecting other pods. The readiness probe removes a pod from Service endpoints until it can serve traffic, and the liveness probe restarts the container if the application stops responding on `/health` (backend) or `/` (frontend).

## 10. Application and API Verification

The frontend was accessed at `http://localhost:8081` through the existing port-forward. The following screenshots show the live application and API responses from the deployed Kubernetes pods.

![Figure 12: Online Bookstore homepage and book catalogue](screenshots/13-app-homepage-catalogue.jpg)

**Figure 12: Online Bookstore homepage and book catalogue**

*The React frontend displays the header "Campus Bookstore" and the seeded catalogue from PostgreSQL: "The Kubernetes Book" by Nigel Poulton ($29.99) and "Designing Data-Intensive Applications" by Martin Kleppmann ($45.00), each with a "Place demo order" button. It verifies the frontend loads and can reach the backend API.*

![Figure 13: Successful demo order with HTTP 201 Created response](screenshots/14-app-demo-order-201.jpg)

**Figure 13: Successful demo order with HTTP 201 Created response**

*A live `POST /api/orders` request from the browser returned HTTP 201 Created with `{"message":"Demo order accepted","bookIds":[1],"orderId":"ORD-1797571717562"}`. The response is displayed over the running application page. It verifies the order endpoint and the 201 status code.*

![Figure 14: GET /api/books response from the deployed backend](screenshots/16-app-api-books-response.jpg)

**Figure 14: GET /api/books response from the deployed backend**

*The browser response shows the JSON array of seeded books with IDs, titles, authors, prices and creation timestamps returned through the frontend proxy. It verifies the Kubernetes-to-PostgreSQL connection path.*

![Figure 15: GET /health response from the backend](screenshots/17-app-health-response.jpg)

**Figure 15: GET /health response from the backend**

*The endpoint returns `{"status":"ok"}`. This is the same path used by the Kubernetes liveness and readiness probes. The capture is genuine; the short JSON text appears small because the browser displays it at normal text size.*

![Figure 16: GET /metrics response showing Prometheus metrics](screenshots/18-app-metrics-response.jpg)

**Figure 16: GET /metrics response showing Prometheus metrics**

*The bottom of the Prometheus exposition output shows `http_requests_total` lines for `/health`, `/api/books`, `/metrics` and `/api/orders`, including status codes 200, 201 and 304. It verifies the custom prom-client counter used by Prometheus and the dashboard.*

### 10.1 Verified API and HTTP Summary

| Check | Command / URL | Observed Result | Status |
|---|---|---|---|
| Frontend homepage | GET http://localhost:8081/ | HTTP 200 OK, React HTML served by nginx/1.27.5 | Verified |
| Books catalogue | GET http://localhost:8081/api/books | Two seeded books returned from PostgreSQL | Verified |
| Demo order | POST http://localhost:8081/api/orders with `{"bookIds":[1]}` | HTTP 201 Created with orderId `ORD-1797571717562` | Verified |
| Backend health | GET http://localhost:8081/health | `{"status":"ok"}` | Verified |
| Prometheus metrics | GET http://localhost:8081/metrics | Prometheus text format; `http_requests_total` present | Verified |

## 11. Prometheus Configuration and Scrape Targets

Prometheus is deployed in the `monitoring` namespace with a ConfigMap named `prometheus-config` created from `prometheus/prometheus.yml`. The global scrape interval is 15 seconds. The ServiceAccount and RBAC objects in `monitoring/01-prometheus-rbac.yaml` allow the `kubernetes-cadvisor` job to scrape the kubelet through the Kubernetes API.

| Job name | Target / endpoint | Purpose | Health |
|---|---|---|---|
| bookstore-backend | backend.bookstore.svc.cluster.local:3000/metrics | Application HTTP request metrics from the Express backend | UP |
| kube-state-metrics | kube-state-metrics.monitoring.svc.cluster.local:8080/metrics | Kubernetes object state such as pod readiness and deployment replicas | UP |
| kubernetes-cadvisor | https://kubernetes.default.svc/api/v1/nodes/minikube/proxy/metrics/cadvisor | Container CPU and memory usage from the kubelet cAdvisor endpoint | UP |
| prometheus | localhost:9090 | Prometheus self-monitoring | UP |

![Figure 17: Prometheus Targets page with all scrape targets UP](screenshots/19-prometheus-targets.jpg)

**Figure 17: Prometheus Targets page with all scrape targets UP**

*The Targets page at `http://localhost:9090/targets` shows four scrape pools - `bookstore-backend`, `kube-state-metrics`, `kubernetes-cadvisor` and `prometheus` - each reporting 1/1 up. It verifies Q2 Prometheus configuration and active scraping.*

Configuration reference: [prometheus/prometheus.yml](https://github.com/YUVRAJPATEL18/SSED-ESE-Set-A/blob/main/prometheus/prometheus.yml). Evidence: `evidence/11-prometheus-targets.txt`.

## 12. PromQL Queries, Actual Results and Interpretations

The three required queries were executed in the Prometheus UI at `http://localhost:9090` with controlled live traffic sent to the application. Values are point-in-time results from the live system; they change as traffic changes. The earlier saved evidence files (`evidence/12`-`14`) show the same queries with their own captured values.

### Query 1 - HTTP Request Rate

```bash
sum(rate(http_requests_total[5m]))
```

![Figure 18: PromQL Query 1 result: total HTTP request rate](screenshots/20-promql-http-request-rate.jpg)

**Figure 18: PromQL Query 1 result: total HTTP request rate**

*The Prometheus table shows `{}` -> `0.44175428686472595` requests per second. This is the total rate of HTTP requests across all routes, methods and status codes over a 5-minute window. It shows the application is receiving live traffic.*

**Interpretation:** `http_requests_total` is a counter that increases with every HTTP response. `rate(...[5m])` calculates the average per-second increase over the last 5 minutes. The outer `sum()` combines all label sets (method, route, status code) into one total request rate. The observed value of about **0.44 requests/second** means the backend handled roughly 133 requests over the 5-minute window; the earlier evidence snapshot value was `0.2369` req/s.

### Query 2 - HTTP Status Counts

```bash
sum by (status_code) (http_requests_total)
```

![Figure 19: PromQL Query 2 result: cumulative HTTP requests grouped by status code](screenshots/21-promql-status-code-counts.jpg)

**Figure 19: PromQL Query 2 result: cumulative HTTP requests grouped by status code**

*The table shows status_code 200 -> 323, status_code 201 -> 6 and status_code 304 -> 5. It shows the distribution of responses by HTTP status code, including successful reads (200), created orders/books (201) and cached responses (304).*

**Interpretation:** `sum by (status_code)` groups all request counters by their HTTP status label. The result separates successful responses from client and server errors. The observed values show **323** HTTP 200 responses, **6** HTTP 201 responses and **5** HTTP 304 responses. The alert rule uses the same metric filtered with `status_code=~"5.."` to detect server errors. The earlier evidence snapshot showed 200 -> 84 and 201 -> 21.

### Query 3 - Bookstore Namespace CPU Usage

```bash
sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
```

![Figure 20: PromQL Query 3 result: CPU usage of bookstore namespace containers](screenshots/22-promql-bookstore-cpu-usage.jpg)

**Figure 20: PromQL Query 3 result: CPU usage of bookstore namespace containers**

*The Prometheus table shows `{}` -> `0.03134116012527403`. This is the total CPU cores per second used by application containers in the `bookstore` namespace, taken from kubelet cAdvisor metrics. It verifies container-level resource monitoring.*

**Interpretation:** `container_cpu_usage_seconds_total` is a counter of CPU time consumed by containers. The label filters keep only the `bookstore` namespace, exclude the empty container label and exclude the `POD` pause container, so only application containers (frontend, backend, PostgreSQL) are counted. The `rate(...[5m])` gives CPU seconds per second, which is equivalent to CPU cores. The observed value is about **0.031 cores**, meaning the namespace uses roughly 3% of one CPU core on average; the earlier evidence snapshot value was `0.00599` cores/s.

| Query | Required expression | Observed result at capture | Earlier evidence file |
|---|---|---|---|
| 1 | sum(rate(http_requests_total[5m])) | 0.44175428686472595 req/s | evidence/12-promql-query1.txt: 0.23690856034010283 |
| 2 | sum by (status_code) (http_requests_total) | 200: 323, 201: 6, 304: 5 | evidence/13-promql-query2.txt: 200: 84, 201: 21 |
| 3 | sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m])) | 0.03134116012527403 cores/s | evidence/14-promql-query3.txt: 0.005989447132887702 |

## 13. Grafana Dashboard and Panel Explanations

Grafana 11.3.0 runs in the `monitoring` namespace and is accessed locally at `http://localhost:3002` through `kubectl port-forward -n monitoring svc/grafana 3002:3000`. The Prometheus datasource is provisioned from `monitoring/04-grafana.yaml` with UID `prometheus`, URL `http://prometheus.monitoring.svc.cluster.local:9090`, and is set as the default datasource.

![Figure 21: Grafana Prometheus datasource connection test](screenshots/23-grafana-prometheus-datasource.jpg)

**Figure 21: Grafana Prometheus datasource connection test**

*The Prometheus datasource settings page shows a successful connection test: "Successfully queried the Prometheus API." It verifies that Grafana can query the Prometheus Service inside the cluster.*

![Figure 22: Online Bookstore Monitoring dashboard with four live panels](screenshots/24-grafana-dashboard.jpg)

**Figure 22: Online Bookstore Monitoring dashboard with four live panels**

*The dashboard shows four active panels using the Prometheus datasource: HTTP Request Rate Over Time, HTTP Requests Grouped by Status Code, Backend CPU Usage, and Backend Pod Availability & Readiness. Live values at capture include about 0.365 req/s, status totals 885 (200), 6 (201), 5 (304), CPU usage around 0.02-0.04 cores/sec, and 1 ready backend pod / 1 available replica. It verifies Q2 dashboard requirement.*

### 13.1 Explanation of the Four Panels

| Panel | PromQL query | What it shows and why it matters |
|---|---|---|
| 1. HTTP Request Rate Over Time | sum(rate(http_requests_total[5m])) | A time-series line of total request throughput in requests per second. It shows traffic patterns and proves the backend is serving requests. |
| 2. HTTP Requests Grouped by Status Code | sum by (status_code) (http_requests_total) | Separate series for each HTTP status code (200, 201, 304 and any 5xx). It helps identify errors and is the basis for the 5xx alert. |
| 3. Backend CPU Usage | sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container="backend"}[5m])) and namespace-total query excluding `POD` | Shows CPU cores per second used by the backend container and by all bookstore application containers. It helps verify resource limits and detect unexpected CPU load. |
| 4. Backend Pod Availability & Readiness | sum(kube_pod_status_ready{namespace="bookstore", pod=~"backend-.*", condition="true"}) and kube_deployment_status_replicas_available{namespace="bookstore", deployment="backend"} | Stat panels showing the number of ready backend pods and available deployment replicas. They confirm the backend is healthy and the readiness probe is working. |

Dashboard export: [monitoring/online-bookstore-monitoring-dashboard.json](https://github.com/YUVRAJPATEL18/SSED-ESE-Set-A/blob/main/monitoring/online-bookstore-monitoring-dashboard.json). API verification evidence: `evidence/15-grafana-dashboard-queries.txt` (panel query results: request rate ~0.298 req/s, status 200=100 and 201=21, backend CPU ~0.00347 cores/s, ready backend pods = 1).

## 14. Grafana Alert Configuration and Alert Transition Evidence

The alert rule **Bookstore High HTTP 5xx Error Rate** is managed in folder `Bookstore`, rule group `bookstore-alerts`, with evaluation interval **30 seconds** and pending duration **for: 2m**. It fires when the percentage of HTTP 5xx responses is greater than **5%** and total traffic is above **0.01 requests/second**.

### 14.1 Alert Rule Definition

| Setting | Configured value |
|---|---|
| Rule name | Bookstore High HTTP 5xx Error Rate |
| Folder / rule group | Bookstore / bookstore-alerts |
| Condition | E (math expression `$C > 5 && $D > 0.01`) |
| Error rate query (A) | `((sum(rate(http_requests_total{status_code=~"5.."}[5m])) or vector(0)) / clamp_min(sum(rate(http_requests_total[5m])), 0.001)) * 100` |
| Traffic guard query (B) | `sum(rate(http_requests_total[5m]))` |
| Threshold | Greater than 5% 5xx error rate, with minimum traffic guard greater than 0.01 req/s |
| Pending duration (`for`) | 2 minutes (120 seconds) |
| Evaluation interval | 30 seconds |
| Division-by-zero protection | `clamp_min(..., 0.001)` in the denominator; `(sum(rate(...)) or vector(0))` in the numerator |
| No-data handling | OK (no-data state); execution error state Alerting |
| Labels / annotations | severity=critical, service=bookstore-backend; summary and description describing the 5% 5xx condition |

The rule JSON export is stored in [monitoring/grafana-alert-rule.json](https://github.com/YUVRAJPATEL18/SSED-ESE-Set-A/blob/main/monitoring/grafana-alert-rule.json) and the live rule configuration from the Grafana API is saved in `evidence/16-grafana-alert-config.txt`.

![Figure 23: Grafana Alert rules list showing the Bookstore High HTTP 5xx Error Rate rule in Normal state](screenshots/25-grafana-alert-rules-normal.jpg)

**Figure 23: Grafana Alert rules list showing the Bookstore High HTTP 5xx Error Rate rule in Normal state**

*The Alerting -> Alert rules page shows folder Bookstore, rule group bookstore-alerts with evaluation interval 30s, and one Grafana-managed rule named "Bookstore High HTTP 5xx Error Rate" with State Normal, Health ok and summary "Online Bookstore HTTP 5xx error rate exceeded 5% for 2 consecutive minutes". It verifies the rule exists and evaluates to Normal under healthy traffic.*

### 14.2 Controlled Error Test and State Transitions

To demonstrate the alert without modifying application code, a controlled test sent `POST /api/books` requests with an invalid numeric price (`"price": "invalid"`) alongside normal `GET /api/books` requests. PostgreSQL rejects the invalid numeric cast, the backend error handler returns a genuine HTTP 500 response, and the `http_requests_total` counter records the 5xx status. Normal (200) traffic keeps the total traffic above the minimum guard.

```bash
# Controlled test traffic used for the alert demonstration
while true; do
  curl -s -o /dev/null -X POST -H "Content-Type: application/json" \
    -d '{"title":"Alert Test","author":"Test","price":"invalid"}' \
    http://localhost:8081/api/books
  curl -s -o /dev/null http://localhost:8081/api/books
  sleep 0.4
done
# Traffic was stopped after the Firing state was captured; the condition then cleared.
```

| State | Time (UTC) | Observed rule status / activeAt / value | Evidence file |
|---|---|---|---|
| Inactive / Normal (before test) | Before test | state: inactive; totals.inactive = 1 | evidence/17-grafana-alert-status.txt (INITIAL RULE STATUS) |
| Pending | Last evaluation 04:54:00Z; activeAt 04:52:30Z | state: pending; alert state: Pending; value: 1e+00; totals.pending = 1 | evidence/17-grafana-alert-status.txt (AFTER 2.5 MIN 5xx TRAFFIC) |
| Firing / Alerting | 04:55:00Z and 04:55:30Z; activeAt 04:54:30Z | state: firing; alert state: Alerting; value: 1e+00; totals.alerting = 1 | evidence/17-grafana-alert-status.txt (FIRING CHECK) |
| Recovered / Normal | Last evaluation 05:07:00Z; activeAt 04:58:30Z | state: inactive; alert state: Normal; totals.normal = 1 | evidence/18-grafana-alert-recovery.txt |

The transition sequence demonstrates the full alert lifecycle: the condition became true, stayed true through the pending period, fired after the 2-minute `for` duration, and returned to Normal after the 5xx traffic stopped and the 5-minute rate window cleared. During the controlled test the backend pod remained 1/1 Running and Ready.

> **Note:** Live alert state capture note: the rule configuration and Pending/Firing/Recovered transitions are backed by the actual Grafana ruler API responses saved in evidence/16, evidence/17 and evidence/18, and the Normal state is shown in the screenshot above. A separate expanded rule-view screenshot was not captured; the exact threshold, for duration and evaluation interval are documented from the rule export and live API evidence.

## 15. GitHub Repository and Pull Request Details

The complete project is committed to the `main` branch of the forked GitHub repository and proposed to the original repository through an open Pull Request. The Pull Request is **not merged**.

| Item | Value |
|---|---|
| Forked repository | [https://github.com/YUVRAJPATEL18/SSED-ESE-Set-A](https://github.com/YUVRAJPATEL18/SSED-ESE-Set-A) |
| Original repository | [https://github.com/atindeRR/SSED-ESE-Set-A](https://github.com/atindeRR/SSED-ESE-Set-A) |
| Branch | main |
| Pull Request | [PR #43 - SSED_ESE_SETA \| Yuvraj_Patel_202401100300290](https://github.com/atindeRR/SSED-ESE-Set-A/pull/43) |
| Pull Request status | Open (not merged) |
| Reported development commits | 731be6f (Phase 1: Dockerfiles and Docker Hub evidence), ff7427f (Phase 2: Kubernetes manifests and deployment evidence), 624b0a6 (Phase 3-6: Prometheus/Grafana monitoring, dashboard, alert rule, evidence and README) |
| Final documentation commit | Documentation, diagrams, screenshots, PDF/DOCX report and README updates are added in the final docs commit on main; see the latest commit on GitHub. |

![Figure 24: GitHub repository homepage with project files and latest commit](screenshots/01-github-repository.jpg)

**Figure 24: GitHub repository homepage with project files and latest commit**

*The forked repository `YUVRAJPATEL18/SSED-ESE-Set-A` shows the project README, directory structure, branch `main`, and the latest commit banner at capture time (624b0a6, Phase 3-6). It verifies the project is published on GitHub.*

![Figure 25: GitHub commit history on the main branch](screenshots/02-github-commits.jpg)

**Figure 25: GitHub commit history on the main branch**

*The commits page lists the development phases for Docker containerization, Kubernetes deployment, and Prometheus/Grafana monitoring, alert rule and evidence. It verifies incremental, traceable work on GitHub.*

![Figure 26: Open Pull Request #43 with student details](screenshots/03-github-pull-request.jpg)

**Figure 26: Open Pull Request #43 with student details**

*Pull Request #43 `SSED_ESE_SETA | Yuvraj_Patel_202401100300290` is open (not merged), proposes merging 3 commits from `YUVRAJPATEL18:main` into `atindeRR:main`, and shows the changed files summary. It verifies the PR submission requirement.*

## 16. Troubleshooting: Real Problems and Solutions

The following problems were actually encountered during implementation and verification, and were resolved without deleting evidence or unnecessarily rebuilding working services.

| Problem encountered | Root cause | Solution and verification |
|---|---|---|
| Docker Hub `429 Too Many Requests` during image pulls inside Minikube | Anonymous containerd pulls from the shared campus/network IP hit Docker Hub rate limits, causing image pull failures / ImagePullBackOff. | Images were built and pushed to Docker Hub under `yuvraj180` first, then loaded into Minikube with `minikube image load yuvraj180/bookstore-backend:1.0.0`, `minikube image load yuvraj180/bookstore-frontend:1.0.0` and `minikube image load postgres:16-alpine`. Deployments use `imagePullPolicy: IfNotPresent` so Kubernetes uses the loaded images. Verified by pods running with images from Docker Hub tags 1.0.0 and 0 updated pulls. |
| Frontend could not reach the backend inside Kubernetes | The original frontend fallback used `http://localhost:3000` when `VITE_API_URL` was unset, which points to the user browser machine, not the backend Service in the cluster. | Changed the fallback in `frontend/src/main.jsx` from `\|\| 'http://localhost:3000'` to `?? ''` so API calls use relative `/api/` paths. Nginx in the frontend pod proxies `/api/`, `/health` and `/metrics` to `http://backend:3000`. Verified with HTTP 200/201 responses through `http://localhost:8081`. |
| Port conflicts on host ports 3000 and 8080 | Unrelated local containers/apps were already using host ports 3000 and 8080. | Kept existing containers untouched and used local port-forward host ports 8081 (frontend), 9090 (Prometheus) and 3002 (Grafana); Kubernetes NodePorts are 30080, 30090 and 30300. Verified all local URLs respond. |
| Grafana alert showed NoData / false positives with zero traffic | `rate(http_requests_total{status_code=~"5.."}[5m])` returns no series when there are no 5xx responses, and dividing by zero total traffic is unsafe. One isolated error under very low traffic could also trigger a misleading alert. | Wrapped the numerator with `(sum(rate(...)) or vector(0))`, protected the denominator with `clamp_min(sum(rate(http_requests_total[5m])), 0.001)`, and added the minimum-traffic guard `$D > 0.01` requests/second. Verified Normal, Pending, Firing and recovery transitions in evidence/17 and evidence/18. |
| Grafana dashboard/alert pages did not render reliably during automated browser capture | Automated browser capture had quota limits; background tabs and rotating Grafana session cookies caused panels/rules to stay in a loading state. Direct inspection also showed the Grafana container panel directory contained source `.tsx` files without built `module.js` files, so automated requests for `/public/app/plugins/panel/timeseries/module.js` returned 404 during capture. | Reused the verified Grafana API results in evidence/15 for dashboard queries and evidence/16-18 for alert configuration/transitions, and captured the final dashboard and alert list screenshots manually from the logged-in browser session (Figures 22 and 23). No application code or Kubernetes configuration was changed for screenshots. |
| Evidence capture browser quota and remote-debugging limits | The previous browser subagent stopped with `RESOURCE_EXHAUSTED (429)` and the Chrome DevTools HTTP endpoints returned 404 even though the WebSocket debugging endpoint was available. | Used the existing authenticated Chrome session over WebSocket for public and local pages, and used manual browser screenshots for the Grafana dashboard and alert list. Application and monitoring services were not restarted or modified. |

## 17. Examination Requirement Verification Checklist

Each requirement was checked against the current repository and live environment on 18 December 2026.

| Requirement | Marks | Status | Evidence / Verified Result |
|---|---|---|---|
| Frontend multi-stage Dockerfile and backend Dockerfile | 6 | Verified | `frontend/Dockerfile`, `backend/Dockerfile`, Figure 5 (local images) |
| Docker image tagging and push to Docker Hub | 4 | Verified | `1.0.0` and `latest` tags on Docker Hub, Figures 3 and 4, `evidence/02-docker-push.txt` |
| Kubernetes namespace, Deployments and Services | 10 | Verified | `bookstore` namespace; 3 pods 1/1 Running; 3 Services; Figures 6-8, `evidence/03`-`05` |
| ConfigMap and Secret usage in pods | 4 | Verified | `bookstore-config` (4 keys), `bookstore-secret` (Opaque, 2 keys), Figure 11 |
| PostgreSQL PVC persistent storage | 4 | Verified | `postgres-pvc` Bound, 1Gi, RWO, mounted at `/var/lib/postgresql/data`, Figure 8 |
| Ingress / NodePort and end-to-end connectivity | 4 | Verified | Ingress `bookstore-ingress` host `bookstore.local`; NodePort 30080; app HTTP 200/201, Figures 9, 10, 12, 13 |
| Resource requests/limits and liveness/readiness probes | 4 | Verified | Backend 100m/300m CPU, 128Mi/256Mi; frontend 50m/200m, 64Mi/128Mi; `/health` probes; `evidence/09` |
| Q1 demonstration and deployment evidence | 4 | Verified | `evidence/01`-`10` and screenshots in this report |
| Q1 documentation and submission quality | 4 | Verified | README, PDF/DOCX/Markdown report, viva notes, checklist, open PR #43 |
| Backend `/metrics` endpoint and prom-client instrumentation | 6 | Verified | `backend/src/server.js`, `evidence/10`, Figure 16 |
| Prometheus scrape configuration and UP targets | 6 | Verified | Four targets UP: bookstore-backend, kube-state-metrics, kubernetes-cadvisor, prometheus; Figure 17, `evidence/11` |
| Three PromQL queries with actual results and interpretation | 8 | Verified | Figures 18-20 and Section 12; `evidence/12`-`14` |
| Grafana Prometheus datasource and four-panel dashboard | 15 | Verified | Datasource test success (Figure 21), four live panels (Figure 22), `evidence/15` |
| Grafana alert rule and transition demonstration | 10 | Verified | Rule `Bookstore High HTTP 5xx Error Rate`, >5%, 2m, 30s, clamp_min and traffic guard; Normal screenshot (Figure 23); Pending/Firing/Recovered API evidence (`evidence/16`-`18`) |
| Q2 documentation and monitoring evidence | 5 | Verified | README, report sections 11-14, `evidence/11`-`18` |

All 100 marks of requirements are mapped and verified. The Pull Request to the original repository exists and remains open (not merged), as required.

## 18. Conclusion and Final Project Status

The Online Bookstore application was successfully containerized, published to Docker Hub, deployed to Minikube Kubernetes, exposed through Services and Ingress, and monitored with Prometheus and Grafana. The application serves the React frontend through Nginx, proxies API calls to the Node.js backend, stores data in PostgreSQL on a Bound PersistentVolumeClaim, and returns the expected responses for the catalogue, demo order, health check and Prometheus metrics endpoints.

Prometheus scrapes four healthy targets, including the backend `/metrics` endpoint, Kubernetes cAdvisor metrics and kube-state-metrics. The three required PromQL queries were executed with live results and clear interpretations. The Grafana dashboard displays four live panels (request rate, status-code counts, CPU usage and backend pod availability/readiness), and the alert rule **Bookstore High HTTP 5xx Error Rate** was shown to follow the complete Normal -> Pending -> Firing -> Normal lifecycle with genuine HTTP 500 errors generated through the normal error-handling path.

All Q1 and Q2 deliverables are present in the local project directory and on GitHub. The Pull Request #43 to `atindeRR/SSED-ESE-Set-A` is open and was not merged. The project is ready for practical examination demonstration and viva.

### 18.1 Key Links

- Repository: [https://github.com/YUVRAJPATEL18/SSED-ESE-Set-A](https://github.com/YUVRAJPATEL18/SSED-ESE-Set-A)
- Pull Request #43: [https://github.com/atindeRR/SSED-ESE-Set-A/pull/43](https://github.com/atindeRR/SSED-ESE-Set-A/pull/43)
- Docker Hub frontend: [https://hub.docker.com/r/yuvraj180/bookstore-frontend/tags](https://hub.docker.com/r/yuvraj180/bookstore-frontend/tags)
- Docker Hub backend: [https://hub.docker.com/r/yuvraj180/bookstore-backend/tags](https://hub.docker.com/r/yuvraj180/bookstore-backend/tags)
- Local frontend: http://localhost:8081  |  Prometheus: http://localhost:9090  |  Grafana: http://localhost:3002
- Evidence directory: `evidence/` (01-18)  |  Screenshots: `documentation/screenshots/`  |  Diagrams: `documentation/diagrams/`

### 18.2 Security and Cleanup Notes

No passwords, tokens, cookies or authentication secrets are included in this report or its screenshots. The Kubernetes Secret manifest uses placeholder/demo values for the local examination environment; a production deployment should use an external secret manager or sealed secrets and should not store credentials in Git. Existing unrelated containers and Kubernetes resources were left untouched throughout the work.
