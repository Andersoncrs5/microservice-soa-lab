# microservice-soa-lab

[![CI](https://github.com/Andersoncrs5/microservice-soa-lab/actions/workflows/ci.yml/badge.svg?branch=development)](https://github.com/Andersoncrs5/microservice-soa-lab/actions/workflows/ci.yml)
[![CodeQL](https://github.com/Andersoncrs5/microservice-soa-lab/actions/workflows/codeql.yml/badge.svg?branch=development)](https://github.com/Andersoncrs5/microservice-soa-lab/actions/workflows/codeql.yml)

A lab for service-oriented microservices: five Spring Boot 4.2 / Java 25 services that process an order by calling each
other over REST. It has the same domain as
[microservice-ead-lab](https://github.com/Andersoncrs5/microservice-ead-lab), which does it with events, so the two
architectures can be compared.

> **Status:** the infrastructure, the observability and the CI are ready. The services start and report their health,
> and have no business logic yet.

## How an order will flow

```mermaid
flowchart LR
    client([Client]) -->|POST /orders| order[order-api]
    order -->|1. reserve stock| inventory[inventory-ms]
    order -->|2. charge| payment[payment-ms]
    order -->|3. schedule| delivery[delivery-ms]
```

order-api calls each service in sequence and undoes the previous steps when one fails
([ADR 7](docs/adr/0007-order-api-orchestrates-over-rest.md)). Each service has its own database schema.

## Run

You need Docker with Compose.

```bash
docker compose -f infra/docker-compose.yml up -d --build
```

| What | URL |
|------|-----|
| order-api | http://localhost:8081/actuator/health |
| payment-ms | http://localhost:8082/actuator/health |
| inventory-ms | http://localhost:8083/actuator/health |
| delivery-ms | http://localhost:8084/actuator/health |
| notification-ms | http://localhost:8085/actuator/health |
| API docs of a service | `/swagger-ui.html` on its port |
| Grafana, dashboards in the folder "Lab" (admin/admin) | http://localhost:3000 |
| Jaeger | http://localhost:16686 |
| Pyroscope | http://localhost:4040 |
| Mailpit | http://localhost:8025 |
| VictoriaMetrics · vmalert · Alertmanager | http://localhost:8428 · http://localhost:8880 · http://localhost:9093 |
| Alloy | http://localhost:12345 |

The ports are the same as in the event-driven lab, so stop one before starting the other.

To run a service from the IDE, stop its container and start it with no configuration: the defaults point to
`localhost`. Passwords and options are in [infra/.env.example](infra/.env.example); copy it to `infra/.env` to change
them.

`docker compose -f infra/docker-compose.yml down` stops everything. Add `-v` to erase the data too.

## Develop

Each service is an independent Maven project. From its folder:

```bash
./mvnw spotless:apply   # formats the code
./mvnw verify           # what CI runs
```

`verify` runs the tests (Testcontainers, so Docker must be running), SpotBugs, PMD/CPD and the coverage gate of 60%.

Work goes to `development` by pull request, and from there to `main`.

## Documentation

- [Observability](docs/observability.md): what each dashboard answers, and what to do about each alert
- [Architecture decisions](docs/adr/README.md): why things are the way they are

## Layout

| Folder | Content |
|--------|---------|
| `src/<service>` | One Maven project and one Dockerfile per service |
| `infra/` | Compose file and the configuration of everything it starts |
| `config/quality/` | SpotBugs and PMD rules shared by all services |
| `docs/` | Guides and architecture decisions |
| `.github/` | CI, CodeQL and Dependabot |
