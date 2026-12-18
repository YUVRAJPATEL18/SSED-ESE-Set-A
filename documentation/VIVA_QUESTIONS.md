# Viva Preparation — SSED (AI316B) ESE Set A: Online Bookstore

Short answers for practical examination and viva. **Student:** Yuvraj Patel (`202401100300290`).

## 1. Docker and Dockerfiles

**Q1. What is Docker and why did you use it in this project?**
**Answer:** Docker packages an application with its libraries and settings into a single image. That image runs the same way on any machine. In this project, Docker builds the React frontend and Node.js backend images, and those images run inside Kubernetes without installing dependencies on every machine.

**Q2. What is a Dockerfile?**
**Answer:** A Dockerfile is a text file with instructions to build a Docker image. `FROM` chooses the base image, `COPY` copies files, `RUN` executes build commands, `ENV` sets environment variables, `USER` sets the runtime user, `EXPOSE` documents the port, and `CMD` starts the application.

**Q3. Explain your backend Dockerfile.**
**Answer:** It uses `node:20-alpine`. It copies `package*.json` first so dependency layers are cached. It runs `npm install --omit=dev && npm cache clean --force` to install only production packages and keep the image small. It then copies the source, sets `NODE_ENV=production`, runs as the non-root `node` user, exposes port `3000`, and starts `node src/server.js`.

**Q4. Explain your frontend Dockerfile and why it uses multi-stage build.**
**Answer:** The frontend has two stages. The builder stage uses `node:20-alpine` to install dependencies and run `npm run build`, which creates static files in `/app/dist`. The runtime stage uses `nginx:1.27-alpine` and copies only `dist/` and `nginx.conf`. This removes Node.js, source code and `node_modules` from the final image, so the image is small (76.1 MB) and has less attack surface.

**Q5. Why did you copy `package*.json` before the rest of the source code?**
**Answer:** Docker builds images in layers. If `package.json` and `package-lock.json` do not change, Docker reuses the cached `npm install` layer. Only source code layers are rebuilt, which makes rebuilds faster.

**Q6. What does `.dockerignore` do?**
**Answer:** It prevents files such as `node_modules`, `.env` and local build output from being sent to the Docker build context. This makes builds faster and avoids copying secrets or unnecessary files into the image.

**Q7. Why did you run the backend as a non-root user?**
**Answer:** If an attacker compromises the container, a non-root user has fewer permissions inside the container. Running as `USER node` is a basic security best practice.

**Q8. What is the difference between an image and a container?**
**Answer:** An image is a read-only template with application files and settings. A container is a running instance of that image with its own writable layer, network and processes.

## 2. Docker Hub and Image Tags

**Q9. What is Docker Hub and what did you push to it?**
**Answer:** Docker Hub is a public container image registry. We pushed two images under the `yuvraj180` account: `yuvraj180/bookstore-frontend:1.0.0`, `yuvraj180/bookstore-frontend:latest`, `yuvraj180/bookstore-backend:1.0.0` and `yuvraj180/bookstore-backend:latest`.

**Q10. Why use both `1.0.0` and `latest` tags?**
**Answer:** `1.0.0` is a fixed version tag for reproducible deployments. `latest` is a moving convenience tag for the newest build. Kubernetes manifests use the fixed `1.0.0` tag.

**Q11. What was the Docker Hub 429 problem and how did you solve it?**
**Answer:** Anonymous image pulls inside Minikube hit Docker Hub rate limit `429 Too Many Requests` on the shared network. We first pushed the verified images to Docker Hub, then loaded them into Minikube with `minikube image load yuvraj180/bookstore-backend:1.0.0`, `minikube image load yuvraj180/bookstore-frontend:1.0.0` and `minikube image load postgres:16-alpine`. The Deployments use `imagePullPolicy: IfNotPresent`, so Kubernetes uses the local loaded images and does not pull again.

## 3. Kubernetes and Minikube

**Q12. What is Kubernetes and what is Minikube?**
**Answer:** Kubernetes is a container orchestration platform. It schedules containers, restarts failed pods, exposes Services and manages configuration. Minikube is a local single-node Kubernetes cluster for learning and development. We used Minikube v1.39.0 with the Docker driver.

**Q13. What is a Pod?**
**Answer:** A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers that share networking and storage. Our application has three pods: frontend, backend and postgres.

**Q14. What is a Deployment and why use it instead of a bare Pod?**
**Answer:** A Deployment manages replica pods and rolling updates. If a pod fails or a node restarts, the Deployment controller creates a replacement pod to keep the desired replica count. Our Deployments keep one pod each for frontend, backend and postgres.

**Q15. What is a Service and why do pods need one?**
**Answer:** Pod IPs change when pods are recreated. A Service gives a stable DNS name and virtual IP and load-balances traffic to pods selected by labels. Our Services are `frontend`, `backend` and `postgres`.

**Q16. What is the difference between ClusterIP and NodePort?**
**Answer:** `ClusterIP` exposes a Service only inside the cluster (for example `backend:3000` and `postgres:5432`). `NodePort` exposes a Service on a port on every node (for example frontend `80:30080`), so external clients can reach it.

**Q17. Why did you use port-forward instead of NodePort locally?**
**Answer:** Host ports `3000` and `8080` were already used by unrelated local applications, so we kept NodePorts in Kubernetes and used `kubectl port-forward` on free host ports: frontend `8081`, Prometheus `9090` and Grafana `3002`. This avoided conflicts without changing other applications.

**Q18. What is a Namespace?**
**Answer:** A Namespace divides cluster resources into virtual groups. We used `bookstore` for the application and `monitoring` for Prometheus, kube-state-metrics and Grafana.

## 4. Configuration and Storage

**Q19. What is a ConfigMap and how is it used here?**
**Answer:** A ConfigMap stores non-sensitive configuration as key-value pairs. Our `bookstore-config` holds `DB_HOST=postgres.bookstore.svc.cluster.local`, `DB_PORT=5432`, `DB_NAME=bookstore` and `PORT=3000`. Pods read it using `configMapKeyRef`.

**Q20. What is a Secret and how is it different from a ConfigMap?**
**Answer:** A Secret stores sensitive data such as usernames and passwords. Kubernetes stores the values base64-encoded and can restrict access with RBAC. Our `bookstore-secret` stores `POSTGRES_USER` and `POSTGRES_PASSWORD`, injected using `secretKeyRef`. Passwords are not printed in the report.

**Q21. What is a PVC and why does PostgreSQL need one?**
**Answer:** A PersistentVolumeClaim requests persistent storage from Kubernetes. Containers are ephemeral; if the PostgreSQL pod is recreated, data in the container filesystem would be lost. `postgres-pvc` (1Gi, ReadWriteOnce) stores the database files, so the books table survives pod restarts. Its status is `Bound`.

**Q22. Why did you set `PGDATA=/var/lib/postgresql/data/pgdata`?**
**Answer:** When a volume is mounted at `/var/lib/postgresql/data`, a `lost+found` directory may exist. PostgreSQL `initdb` can fail if the data directory is not empty. Setting `PGDATA` to a subdirectory avoids this problem.

**Q23. What is an Ingress?**
**Answer:** An Ingress is an HTTP routing rule for cluster services. Our `bookstore-ingress` uses class `nginx`, host `bookstore.local`, path `/` and routes traffic to the `frontend` Service on port `80`. It needs an Ingress controller; the manifest declares `ingressClassName: nginx`.

## 5. Health Probes and Resources

**Q24. What is the difference between a readiness probe and a liveness probe?**
**Answer:** A readiness probe checks whether a pod is ready to receive traffic. If it fails, the pod is removed from Service endpoints. A liveness probe checks whether the container is still alive. If it fails, Kubernetes restarts the container. The backend uses `/health` for both, and the frontend uses `/`.

**Q25. What are resource requests and limits?**
**Answer:** Requests are the minimum CPU and memory guaranteed for scheduling. Limits are the maximum a container can use. Backend requests `100m` CPU / `128Mi` memory and limits `300m` / `256Mi`. Frontend requests `50m` / `64Mi` and limits `200m` / `128Mi`. This stops one pod from starving other pods.

## 6. Application Architecture and Database

**Q26. Explain the three-tier architecture of your application.**
**Answer:** Tier 1 is the React/Vite user interface served by Nginx. Tier 2 is the Node.js/Express REST API. Tier 3 is PostgreSQL 16 with persistent storage. Nginx proxies `/api/`, `/health` and `/metrics` to the backend Service; the backend connects to PostgreSQL using `postgres.bookstore.svc.cluster.local:5432`.

**Q27. How does the frontend find the backend inside Kubernetes?**
**Answer:** The React app calls relative URLs such as `/api/books`. The frontend Nginx config proxies `/api/` to `http://backend:3000/api/`. Kubernetes DNS resolves `backend` to the `backend` ClusterIP Service, which forwards to a ready backend pod.

**Q28. How does the backend connect to PostgreSQL?**
**Answer:** The backend builds `DATABASE_URL` from environment variables: `postgresql://$(POSTGRES_USER):$(POSTGRES_PASSWORD)@$(DB_HOST):$(DB_PORT)/$(DB_NAME)`. `POSTGRES_USER` and `POSTGRES_PASSWORD` come from the Secret; `DB_HOST`, `DB_PORT` and `DB_NAME` come from the ConfigMap. `DB_HOST` resolves through CoreDNS to the `postgres` Service.

**Q29. What data does PostgreSQL store and how is it seeded?**
**Answer:** The `books` table has `id`, `title`, `author`, `price` and `created_at`. On startup, the backend runs `CREATE TABLE IF NOT EXISTS books` and inserts two seeded books if the table is empty: "The Kubernetes Book" and "Designing Data-Intensive Applications".

## 7. Prometheus and PromQL

**Q30. How does the backend expose metrics?**
**Answer:** It uses the `prom-client` library. `client.collectDefaultMetrics()` exposes Node.js and process metrics. A custom counter `http_requests_total{method, route, status_code}` is incremented in Express middleware when each response finishes. `GET /metrics` returns the Prometheus text format.

**Q31. What does Prometheus scrape in your project?**
**Answer:** Four targets, all UP: `bookstore-backend` at `backend.bookstore.svc.cluster.local:3000/metrics`, `kube-state-metrics` at `kube-state-metrics.monitoring.svc.cluster.local:8080/metrics`, `kubernetes-cadvisor` through the Kubernetes API node proxy, and `prometheus` itself at `localhost:9090`. The scrape interval is 15 seconds.

**Q32. What is PromQL? Explain the three queries you executed.**
**Answer:** PromQL is the query language for Prometheus metrics.
1. `sum(rate(http_requests_total[5m]))` — total HTTP requests per second averaged over 5 minutes, across all routes and status codes. Observed about `0.44 req/s`.
2. `sum by (status_code) (http_requests_total)` — cumulative request count grouped by HTTP status code. Observed `200: 323`, `201: 6`, `304: 5`.
3. `sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))` — CPU cores per second used by application containers in the `bookstore` namespace, excluding the pause container. Observed about `0.031 cores/s`.

**Q33. Why use `rate()` and `sum()` together?**
**Answer:** `rate()` converts a cumulative counter into a per-second rate over a time window. `sum()` adds all label combinations into one total value.

**Q34. What is `container!="POD"` in the CPU query?**
**Answer:** cAdvisor exposes a special `POD` container that represents the pod-level pause container. Excluding it avoids counting infrastructure overhead and keeps the result limited to real application containers.

**Q35. How does the backend `/metrics` endpoint lead to the CPU metric?**
**Answer:** They are separate sources. `http_requests_total` comes from the backend `/metrics` endpoint scraped by the `bookstore-backend` job. `container_cpu_usage_seconds_total` comes from kubelet cAdvisor through the `kubernetes-cadvisor` job. Prometheus stores both and Grafana uses both.

## 8. Grafana Dashboard and Alerting

**Q36. How is Grafana connected to Prometheus?**
**Answer:** Grafana has a provisioned Prometheus datasource named `Prometheus` (UID `prometheus`) pointing to `http://prometheus.monitoring.svc.cluster.local:9090`. It is the default datasource. The datasource connection test reported "Successfully queried the Prometheus API."

**Q37. Explain the four panels in the Online Bookstore Monitoring dashboard.**
**Answer:**
1. **HTTP Request Rate Over Time** — `sum(rate(http_requests_total[5m]))`, shows request throughput in req/s.
2. **HTTP Requests Grouped by Status Code** — `sum by (status_code) (http_requests_total)`, shows counts per HTTP status (200, 201, 304 and any errors).
3. **Backend CPU Usage** — `sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container="backend"}[5m]))` and the namespace-total CPU query, shows CPU cores per second.
4. **Backend Pod Availability & Readiness** — `sum(kube_pod_status_ready{...condition="true"})` and `kube_deployment_status_replicas_available{...}`, shows ready backend pods and available replicas (value 1).

**Q38. What is the alert rule you configured?**
**Answer:** `Bookstore High HTTP 5xx Error Rate` in folder `Bookstore`, rule group `bookstore-alerts`. It checks whether the HTTP 5xx error rate is greater than 5% for 2 consecutive minutes, with evaluation every 30 seconds, and only when total traffic is above 0.01 requests/second.

**Q39. What is an HTTP 5xx error?**
**Answer:** An HTTP status code from 500 to 599 means a server-side error. In our test, `POST /api/books` with `"price": "invalid"` caused PostgreSQL to reject the numeric value, and the backend returned `500 Internal server error`. This is a genuine server error handled by the existing error middleware.

**Q40. How do you calculate the 5xx error rate in the alert rule?**
**Answer:** The numerator is the rate of 5xx responses: `(sum(rate(http_requests_total{status_code=~"5.."}[5m])) or vector(0))`. The denominator is total request rate protected by `clamp_min(..., 0.001)`. The ratio is multiplied by 100 to get a percentage. A second query checks total traffic `$D > 0.01`, and the condition is `$C > 5 && $D > 0.01`.

**Q41. Why use `clamp_min` and the `or vector(0)` wrapper?**
**Answer:** If there are no 5xx responses, the 5xx selector returns no series, so the numerator would be missing. `or vector(0)` turns that into zero. `clamp_min` keeps the denominator at least `0.001`, avoiding division by zero. The `$D > 0.01` traffic guard prevents false alerts when traffic is almost zero.

**Q42. Explain the alert states Normal, Pending and Alerting (Firing).**
**Answer:** **Normal** means the condition is false. **Pending** means the condition is true but has not stayed true for the required `for: 2m` duration yet. **Alerting/Firing** means the condition stayed true for 2 minutes. In our evidence, the rule moved from inactive to pending, then firing, and later back to Normal after 5xx traffic stopped and the 5-minute rate window cleared.

**Q43. Why did the alert demo not need code changes?**
**Answer:** The backend already validates/handles database errors and returns HTTP 500 through its error middleware. Sending an invalid numeric price triggers a real PostgreSQL cast error and a real 500 response, while normal GET requests keep traffic above the guard. No temporary code change was needed.

## 9. Git and Submission

**Q44. What is the Pull Request status?**
**Answer:** Pull Request #43, `SSED_ESE_SETA | Yuvraj_Patel_202401100300290`, is open against `atindeRR/SSED-ESE-Set-A` from `YUVRAJPATEL18:main`. It was not merged, as required by the examination instructions.

**Q45. Where is the evidence stored?**
**Answer:** Command and API evidence is stored in `evidence/` (files 01 to 18). Browser screenshots are in `documentation/screenshots/`, diagrams are in `documentation/diagrams/`, and the full report is in `documentation/PROJECT_DOCUMENTATION.pdf`, `.docx` and `.md`.
