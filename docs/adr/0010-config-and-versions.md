# 10. Configuration by environment variables, pinned image versions

Date: 2027-01-01 · Status: Accepted

## Decision
- Passwords and users have defaults in the compose file (`${VAR:-default}`); `infra/.env.example` lists them and a
  local `infra/.env` (git-ignored) overrides them.
- Services read `DB_URL`, `DB_USER`, `DB_PASSWORD` and `OTLP_TRACES_ENDPOINT`, with
  localhost defaults in `application.yaml` so they also run from the IDE.
- Every image has a fixed version; `latest` is never used. Java base images pin the major (25).

## Consequences
- Upgrades are deliberate commits. The defaults are lab credentials, not secrets.
