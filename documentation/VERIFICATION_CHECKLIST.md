# Verification Checklist — SSED (AI316B) ESE Set A

**Student:** Yuvraj Patel (`202401100300290`)  
**Repository:** https://github.com/YUVRAJPATEL18/SSED-ESE-Set-A  
**Pull Request:** https://github.com/atindeRR/SSED-ESE-Set-A/pull/43 (Open, not merged)  
**Verified on:** 18 December 2026

## Q1. Containerization and Kubernetes Deployment (50 Marks)

| Requirement | Marks | Status | Verified Artifact / Command |
|---|---:|---|---|
| Frontend multi-stage Dockerfile and backend Dockerfile | 6 | Verified | `frontend/Dockerfile`, `backend/Dockerfile`, `evidence/01-docker-images.txt`, screenshot `06-terminal-docker-images.jpg` |
| Image tagging and Docker Hub push (`yuvraj180`) | 4 | Verified | `yuvraj180/bookstore-backend:1.0.0`, `:latest`, `yuvraj180/bookstore-frontend:1.0.0`, `:latest`; `evidence/02-docker-push.txt`; screenshots `04-dockerhub-frontend-tags.jpg`, `05-dockerhub-backend-tags.jpg` |
| Namespace (`bookstore`), Deployments and Services | 10 | Verified | `k8s/00`, `k8s/04`–`k8s/06`; pods 1/1 Running; `evidence/03-k8s-pods.txt`, `evidence/04-k8s-services.txt`; screenshots `07`–`10` |
| ConfigMap and Secret (`bookstore-config`, `bookstore-secret`) | 4 | Verified | `k8s/01-configmap.yaml`, `k8s/02-secret.yaml`; screenshot `12-terminal-configmap-secret.jpg` |
| PostgreSQL PVC (`postgres-pvc`, 1Gi Bound) | 4 | Verified | `k8s/03-database-pvc.yaml`, `evidence/05-k8s-pvc.txt`, screenshot `09-terminal-bookstore-resources.jpg` |
| NodePort / Ingress and end-to-end connectivity | 4 | Verified | `k8s/06-frontend.yaml` (NodePort 30080), `k8s/07-ingress.yaml`; `evidence/06`–`08`; screenshots `11`, `13`, `14` |
| Resource requests/limits and `/health` liveness/readiness probes | 4 | Verified | `k8s/05-backend.yaml`, `k8s/06-frontend.yaml`, `evidence/09-backend-health.txt`, screenshot `17-app-health-response.jpg` |
| Demonstration and deployment evidence | 4 | Verified | `evidence/01`–`10`, screenshots `06`–`18` |
| Documentation and submission quality | 4 | Verified | `README.md`, `documentation/PROJECT_DOCUMENTATION.pdf`, `.docx`, `.md`, `VIVA_QUESTIONS.md`, this checklist; open Pull Request #43 |

## Q2. Monitoring, Dashboarding and Alerting (50 Marks)

| Requirement | Marks | Status | Verified Artifact / Command |
|---|---:|---|---|
| Backend `/metrics` endpoint and `prom-client` instrumentation | 6 | Verified | `backend/src/server.js`, `evidence/10-backend-metrics.txt`, screenshot `18-app-metrics-response.jpg` |
| Prometheus scrape configuration and UP targets | 6 | Verified | `prometheus/prometheus.yml`, `monitoring/02-prometheus.yaml`; 4 targets UP (`bookstore-backend`, `kube-state-metrics`, `kubernetes-cadvisor`, `prometheus`); `evidence/11-prometheus-targets.txt`; screenshot `19-prometheus-targets.jpg` |
| Three PromQL queries executed and interpreted | 8 | Verified | `evidence/12`–`14`; screenshots `20-promql-http-request-rate.jpg`, `21-promql-status-code-counts.jpg`, `22-promql-bookstore-cpu-usage.jpg`; interpretations in report Section 12 |
| Grafana Prometheus datasource and **Online Bookstore Monitoring** dashboard (4 panels) | 15 | Verified | `monitoring/online-bookstore-monitoring-dashboard.json`, `evidence/15-grafana-dashboard-queries.txt`; screenshots `23-grafana-prometheus-datasource.jpg`, `24-grafana-dashboard.jpg` |
| **Bookstore High HTTP 5xx Error Rate** alert rule (`>5%`, `2m`, `30s`, traffic guard) and state transitions | 10 | Verified | `monitoring/grafana-alert-rule.json`, `evidence/16-grafana-alert-config.txt`, `evidence/17-grafana-alert-status.txt` (inactive → pending → firing), `evidence/18-grafana-alert-recovery.txt` (Normal), screenshot `25-grafana-alert-rules-normal.jpg` |
| Documentation and monitoring evidence | 5 | Verified | `README.md`, report Sections 11–14, `evidence/11`–`18` |

## Documentation Deliverables

- [x] `documentation/PROJECT_DOCUMENTATION.pdf` — 32-page report with cover, table of contents, page numbers, clickable links, diagrams, 26 numbered figures with captions/explanations, troubleshooting, checklist and conclusion.
- [x] `documentation/PROJECT_DOCUMENTATION.docx` — editable Word version with the same sections and figures, hyperlinks, headers and page numbers.
- [x] `documentation/PROJECT_DOCUMENTATION.md` — Markdown version of the report with linked screenshots.
- [x] `documentation/VIVA_QUESTIONS.md` — 45 short viva questions and answers.
- [x] `documentation/VERIFICATION_CHECKLIST.md` — this checklist.
- [x] `documentation/screenshots/` — 25 genuine screenshots (Docker Hub, GitHub, terminal/RBAC resource checks, application/API, Prometheus queries, Grafana datasource/dashboard/alert list).
- [x] `documentation/diagrams/` — architecture diagram and application request-flow diagram.
- [x] `evidence/` — 18 verification evidence files (01–18), including alert recovery.
- [x] `README.md` updated with links to documentation, evidence, Docker Hub, repository and Pull Request.

## Notes

- The Pull Request #43 exists and remains **Open** (not merged).
- The alert threshold, `for: 2m`, evaluation interval `30s`, `clamp_min` protection and traffic guard were verified from the rule export and live Grafana API evidence (`evidence/16`), and the Normal state is shown in screenshot `25-grafana-alert-rules-normal.jpg`. Pending, Firing and Recovered transitions are verified in `evidence/17` and `evidence/18`.
- No credentials, passwords, tokens or auth cookies are included in the documentation or screenshots.
