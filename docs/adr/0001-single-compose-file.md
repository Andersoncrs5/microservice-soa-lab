# 1. One docker-compose file for the whole lab

Date: 2027-01-01 · Status: Accepted

## Context
The lab runs five Spring Boot services plus Postgres, a mail server and an observability stack on one laptop.

## Decision
A single `infra/docker-compose.yml` holds everything, with no profiles.
`docker compose -f infra/docker-compose.yml up -d --build` starts the whole lab.
Every port is also published on localhost, so a service can be run from the IDE against the rest.

## Consequences
- One command, one file to read.
- Starting only the infra means naming the services (`docker compose up -d postgres mailpit ...`).
- The ports are the same as in the event-driven lab, so only one of the two can be up at a time.
