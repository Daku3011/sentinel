# Sentinel — Initial Backlog

Use one issue per independently testable change. Add labels such as `type:feature`, `type:bug`, `area:gateway`, `area:auth`, `area:ratelimit`, `area:observability`, `priority:P0`.

## Milestone 0 — Foundation
- [ ] Initialize module (`go.mod`) and directory layout.
- [x] Add root `Makefile` and merged `.gitignore`.
- [x] Add CI workflow (`.github/workflows/ci.yml`, activates once `go.mod` exists).
- [ ] Add config schema and validation.
- [ ] Add local Docker Compose for Redis, PostgreSQL, and two example upstreams (`:9001`, `:9002`).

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
- [ ] Generate API keys securely (`sn_<env>_<prefix>.<secret>`).
- [ ] Hash API keys with versioned server-side pepper (`pepper_id`, HMAC-SHA-256).
- [ ] Add PostgreSQL schema and migrations (`routes` with `version`, `api_keys` with unique `prefix` and `pepper_id`, `audit_events`).
- [ ] Add key create/list/revoke endpoints and `GET /admin/v1/audit-events`.
- [ ] Add route authentication policy and `required_scopes`.
- [ ] Add JWT validation (`issuer`, `audience`, pinned `algorithms`, `clock_skew_seconds`).
- [ ] Add scope enforcement (`403 Forbidden`).
- [ ] Add auth metrics and tests.

## Milestone 3 — Rate limiting
- [ ] Implement token bucket as pure Go component.
- [ ] Implement Redis Lua atomic operation.
- [ ] Add per-route policy (including anonymous route keying).
- [ ] Add `429`, `Retry-After`, and `RateLimit-*` headers.
- [ ] Add Redis outage policy (`on_redis_error`: `fail_closed` default).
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
