# 5. Traces: OTLP to Alloy, Alloy to Jaeger v2

Date: 2027-01-01 · Status: Accepted

## Context
An order crosses several services over HTTP. One trace should show the whole path.

## Decision
- Services export spans with OpenTelemetry (Micrometer Tracing bridge) as OTLP/HTTP to Alloy
  (`http://alloy:4318/v1/traces`), sampling 100%.
- Alloy batches and forwards OTLP/gRPC to Jaeger v2 with in-memory storage.
- Alloy also turns spans into metrics: `spanmetrics` (rate, errors and duration per operation) and `servicegraph` (who
  calls whom). They go to VictoriaMetrics.

## Consequences
- The `traceparent` header is sent only by HTTP clients built from the `RestClient.Builder` that Spring Boot injects.
  A client made with `RestClient.create()` breaks the trace and has no metrics.
- Traces are lost when Jaeger restarts, which is fine for a lab.
- The metrics made from spans depend on 100% sampling.
- Jaeger is pinned to 2.20: from 2.21 on, it removed the v1 HTTP API (`/api/services`, `/api/traces`) that Grafana's
  Jaeger datasource still calls. Revisit when Grafana moves to the v3 API.
