# Containerized Monitoring & Logging Stack (Prometheus + Grafana + Loki)

Safe, local-only observability stack using Docker Compose:
- Prometheus (metrics)
- Grafana (dashboards)
- Loki + Promtail (logs)

## Quick start
1) Create a Grafana password: `openssl rand -base64 32 > secrets/grafana_admin_password.txt`
2) `docker compose up -d`
3) Grafana: http://localhost:3000 (admin / password from secrets file)
4) Prometheus: http://localhost:9090

See `prometheus.yml`, `promtail-config.yml`, and `loki-config.yml` for tuning.
