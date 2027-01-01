# 8. Alerting with vmalert and Alertmanager

Date: 2027-01-01 · Status: Accepted

## Context
Synchronous calls spread failures quickly, so problems and Resilience4j state changes should be visible as alerts.

## Decision
- `vmalert` evaluates `infra/victoriametrics/alerts.yml` every 15s against VictoriaMetrics and writes alert state back.
- Alertmanager receives the alerts and sends them nowhere (`null` receiver); they are seen in its UI (`:9093`) and in
  Grafana through an Alertmanager datasource.
- Starting rules cover the services, containers, Resilience4j, Postgres and the observability stack itself.

## Consequences
- Rules live in Git next to the dashboards. Adding a real receiver is a config change.
- There are no rules about the business yet. They come with the metrics of the services.
