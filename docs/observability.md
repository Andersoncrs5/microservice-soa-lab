# Observability

```mermaid
flowchart LR
    services[Services] -->|metrics| alloy[Alloy]
    services -->|logs| alloy
    services -->|traces| alloy
    services -->|profiles| pyroscope[Pyroscope]
    exporter[Postgres exporter] --> alloy
    docker[Containers] -->|cAdvisor| alloy
    alloy -->|metrics| vm[VictoriaMetrics]
    alloy -->|metrics made from spans| vm
    alloy --> loki[Loki]
    alloy --> jaeger[Jaeger]
    vm --> vmalert --> alertmanager[Alertmanager]
    vm & loki & jaeger & pyroscope & alertmanager --> grafana[Grafana]
```

## Which dashboard to open

They are in the Grafana folder "Lab" (http://localhost:3000).

| Question | Dashboard |
|----------|-----------|
| Is a service slow or failing over HTTP? Are its calls to the others slow? | Services overview |
| Did a circuit breaker open? Are retries giving up? | Resilience4j |
| Which operation is slow, and who calls whom? | Traces (RED per span) |
| Is a container short of CPU or memory? Did it restart? | Containers |
| What is the JVM doing? | JVM |
| Which method uses the CPU, allocates memory or holds a lock? | Profiles |
| Is the database the problem? | Postgres |
| What did the services write? | Logs |
| Can I trust what I see? | Observability pipeline |

Resilience4j and the calls between services stay empty until the services use them.

Every log line written inside a request has the `traceId`. In Grafana, a line in Loki links to its trace, and a span
links to its logs.

## Alerts

Rules are in [infra/victoriametrics/alerts.yml](../infra/victoriametrics/alerts.yml). They appear in Alertmanager
(http://localhost:9093) and Grafana, and are not sent anywhere.

| Alert | What it usually means | What to do |
|-------|-----------------------|------------|
| `ServiceDown`, `ServiceRestarted` | The service crashed or was redeployed | Read its last logs; check for `ContainerOomKilled` |
| `HighHttp5xxRate` | A dependency is failing, or a bug | Look for errors in Logs, then open a failed trace |
| `HighHeapUsage`, `ContainerMemoryNearLimit` | A leak, or too much load | See allocations in Profiles |
| `ContainerOomKilled` | The container passed its 768 MB | Same as above, or raise `mem_limit` |
| `DatabasePoolExhausted` | Slow transactions, often an HTTP call inside one | Compare with Services overview and Postgres |
| `CircuitBreakerOpen`, `CircuitBreakerHighFailureRate` | A dependency is failing | Fix the dependency; the breaker closes by itself |
| `CircuitBreakerHalfOpenTooLong` | Too few calls to decide | Nothing, if there is no traffic |
| `RetriesExhausted` | Failures outlasted the retries | Check the service that was called |
| `PostgresDown` | The container is down | `docker compose ps` and its logs |
| `PostgresTooManyConnections`, `PostgresDeadlocks` | Concurrency in the database | See Postgres |
| `ObservabilityDown` | A blind spot: other alerts may not fire | See Observability pipeline |

## Limits

- Jaeger keeps traces in memory; a restart erases them.
- There is no link from a span to its profile: Grafana offers it only from Tempo. Open Profiles for the same service
  and time range instead.
