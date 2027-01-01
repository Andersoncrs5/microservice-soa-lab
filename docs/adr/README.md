# Architecture Decision Records

Each record explains one decision: the context, what was chosen and what it costs. A record is not rewritten when things
change. It gets a note, or a newer record that amends it. To add one, copy the structure of the last and take the next
number.

| # | Decision |
|---|----------|
| [0001](0001-single-compose-file.md) | One docker-compose file for the whole lab |
| [0002](0002-container-images.md) | Multi-stage Dockerfile per service on Temurin 25 Alpine |
| [0003](0003-metrics-pipeline.md) | Metrics: Alloy scrapes, VictoriaMetrics stores |
| [0004](0004-logs-pipeline.md) | Logs: JSON on stdout, Alloy ships container logs to Loki |
| [0005](0005-traces-pipeline.md) | Traces: OTLP to Alloy, Alloy to Jaeger v2 |
| [0006](0006-postgres-schema-per-service.md) | One Postgres, one schema and one user per service, tables by JPA |
| [0007](0007-order-api-orchestrates-over-rest.md) | order-api coordinates the order over REST |
| [0008](0008-alerting.md) | Alerting with vmalert and Alertmanager |
| [0009](0009-grafana-as-code.md) | Grafana is provisioned from files |
| [0010](0010-config-and-versions.md) | Configuration by environment variables, pinned image versions |
| [0011](0011-ci-pipeline.md) | CI on GitHub Actions: per-service matrix with quality gates and no external services |
| [0012](0012-container-metrics.md) | Container metrics from the cAdvisor inside Alloy |
| [0013](0013-continuous-profiling.md) | Continuous profiling with Pyroscope |
