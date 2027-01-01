# 3. Metrics: Alloy scrapes, VictoriaMetrics stores

Date: 2027-01-01 · Status: Accepted

## Context
Services ship `micrometer-registry-prometheus`; `spring-boot-starter-opentelemetry` also brings an OTLP metrics
registry. The Postgres exporter can only be scraped.

## Decision
- Grafana Alloy scrapes `/actuator/prometheus` of each service and `postgres-exporter` every 15s, and the observability
  components every 30s. It remote-writes to single-node VictoriaMetrics (15 days retention).
- Each target gets a `service` label; Micrometer adds `application`.
- OTLP metric push from the services is disabled (`management.otlp.metrics.export.enabled: false`).
- `http.server.requests` and `http.client.requests` publish histograms, so p95 latency can be computed on both sides of
  a call between services.

## Consequences
- One path for every metric, and a target that is down shows as `up == 0`.
- Grafana talks to VictoriaMetrics through the Prometheus datasource type (PromQL/MetricsQL).
