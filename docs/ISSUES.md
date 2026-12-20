# Sentinel — Initial Backlog

Use one issue per independently testable change. Add labels such as `type:feature`, `type:bug`, `area:gateway`, `area:auth`, `area:ratelimit`, `area:observability`, `priority:P0`.

## Milestone 0 — Foundation
- [ ] Initialize module and directory layout.
- [ ] Add Makefile and `.gitignore`.
- [ ] Add CI workflow.
- [ ] Add config schema and validation.
- [ ] Add local Docker Compose for Redis, PostgreSQL, and example upstreams.

## Milestone 1 — Proxy
- [ ] Build public HTTP listener.
- [ ] Implement host/path route matching.
- [ ] Implement reverse proxy.
- [ ] Add request ID middleware.
- [ ] Add access logging with redaction.
- [ ] Add health/readiness handlers.
- [ ] Add graceful shutdown.
- [ ] Add integration tests.

## Milestone 2 — Authentication
- [ ] Generate API keys securely.
- [ ] Hash API keys with server-side pepper.
- [ ] Add PostgreSQL schema and migrations.
- [ ] Add key create/list/revoke endpoints.
- [ ] Add route authentication policy.
- [ ] Add JWT validation.
- [ ] Add scope enforcement.
- [ ] Add auth metrics and tests.

## Milestone 3 — Rate limiting
- [ ] Implement token bucket as pure Go component.
- [ ] Implement Redis Lua atomic operation.
- [ ] Add per-route policy.
- [ ] Add 429 and rate-limit headers.
- [ ] Add Redis outage policy.
- [ ] Add multi-instance integration test.

## Milestone 4 — Resilience
- [ ] Add upstream timeout configuration.
- [ ] Add safe retries with jitter.
- [ ] Add circuit breaker.
- [ ] Add slow/failing upstream test fixture.
- [ ] Add resilience metrics.

## Milestone 5 — Observability and release
- [ ] Add Prometheus metrics.
- [ ] Add Grafana dashboard.
- [ ] Add OpenTelemetry tracing.
- [ ] Add k6/vegeta load scenarios.
- [ ] Add security test suite.
- [ ] Write reproducible benchmark report.
- [ ] Write deployment and backup guide.
- [ ] Publish v0.1.0.

## Later
- [ ] Admin dashboard.
- [ ] CLI.
- [ ] OIDC/JWKS key rotation.
- [ ] Alert rules and anomaly detection.
- [ ] Kubernetes deployment.
- [ ] Durable event pipeline (only if justified).
