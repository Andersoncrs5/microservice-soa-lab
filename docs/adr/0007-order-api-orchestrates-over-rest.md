# 7. order-api coordinates the order over REST

Date: 2027-01-01 · Status: Accepted

## Context
This lab has the same domain as the event-driven one, where services react to events and nobody is in charge. Here the
services call each other. Something has to run the steps in order and undo them when one fails: either order-api or a
separate orchestrator service.

## Decision
- order-api calls inventory-ms, payment-ms and delivery-ms in sequence, over REST. If a step fails, it undoes the ones
  already done.
- There is no orchestrator service, no API gateway and no service discovery (Eureka) for now. Services find each other
  by their Compose DNS name.
- The addresses come from `INVENTORY_URL`, `PAYMENT_URL` and `DELIVERY_URL`, with localhost defaults in
  `application.yaml` so order-api also runs from the IDE.
- HTTP calls made by order-api have a connect timeout of 1s and a read timeout of 2s.

## Consequences
- The whole flow can be read in one place, and the client gets the result in the response.
- order-api depends on the three services being up, and its response time is the sum of theirs.
- Undoing a step can fail too, so the calls that undo must be safe to repeat.
- gRPC and a gateway can come later, each with its own record.
