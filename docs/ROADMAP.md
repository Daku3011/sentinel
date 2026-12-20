# Sentinel — Build Plan and Roadmap

This is a suggested 12-week plan at roughly 8–12 focused hours per week. Adjust the pace to coursework and internship commitments. Finish and test each milestone before moving on.

## Before coding: 1–2 days

- [x] Create GitHub repository (active default branch: `main`; enable branch protection in GitHub settings).
- [ ] Install Go stable, Git, Docker Engine + Compose, Make, and an editor.
- [ ] Read Go tour sections on packages, interfaces, errors, concurrency, and testing.
- [x] Create `README.md`, `docs/PRD.md`, `docs/TECH.md`, `docs/API.md`, and `docs/ROADMAP.md`.
- [ ] Create a GitHub Project board: Backlog, Ready, In Progress, Review, Done.
- [x] Add PR template (`.github/PULL_REQUEST_TEMPLATE.md`) and CI skeleton (`.github/workflows/ci.yml`; will pass once `go.mod` lands).
- [ ] Add GitHub issue templates (optional).
- [x] Choose a license (`LICENSE` — MIT).

## Phase 1 — HTTP proxy foundation (Weeks 1–2)

Deliverable: Sentinel proxies requests to a configured upstream.

Tasks:
- [ ] Initialize Go module.
- [ ] Add config loading and validation.
- [ ] Implement HTTP server with read-header and idle timeouts.
- [ ] Implement reverse proxy and route matching.
- [ ] Add request ID middleware.
- [ ] Add graceful shutdown.
- [ ] Add two example upstream services.
- [ ] Write unit and integration tests.
- [ ] Document local run commands.

Exit criteria:
- Two routes reach two different upstreams.
- Unknown route returns 404.
- Invalid config fails at startup with actionable error.
- Shutdown stops accepting new connections and drains in-flight work.

## Phase 2 — Authentication (Weeks 3–4)

Deliverable: API-key and JWT policies.

Tasks:
- [ ] API key generation using `crypto/rand`.
- [ ] Prefix lookup and keyed digest verification.
- [ ] PostgreSQL migrations and repository.
- [ ] Create/list/revoke/expire API key operations.
- [ ] JWT verification with explicit algorithm and claim checks.
- [ ] Scope-based authorization.
- [ ] Redacted structured logging.
- [ ] Integration tests for invalid, expired, revoked credentials.

Exit criteria:
- Raw API keys are shown once and never stored.
- JWT negative cases are tested.
- Admin listener is private and protected.

## Phase 3 — Distributed rate limiting (Weeks 5–6)

Deliverable: Redis-backed token bucket shared by gateway instances.

Tasks:
- [ ] Implement pure token-bucket math.
- [ ] Implement atomic Redis Lua script.
- [ ] Define key schema and TTL.
- [ ] Add per-route capacity/refill configuration.
- [ ] Add 429 response and `Retry-After` behavior.
- [ ] Define Redis outage behavior and configuration.
- [ ] Test two gateway instances against one Redis.
- [ ] Add rate-limit metrics.

Exit criteria:
- Concurrent tests do not exceed configured allowance beyond documented algorithm semantics.
- Two instances share state.
- Redis outage behavior matches the documented policy.

## Phase 4 — Reliability (Weeks 7–8)

Deliverable: Timeouts, retries, and circuit breaker.

Tasks:
- [ ] Configure upstream transport timeouts.
- [ ] Enforce request deadline.
- [ ] Retry only eligible methods and transient errors.
- [ ] Add exponential backoff with jitter.
- [ ] Implement circuit-breaker states.
- [ ] Add slow/failing test upstream.
- [ ] Test no retry after response commit.
- [ ] Test breaker open, half-open, close transitions.

Exit criteria:
- Slow upstream returns a bounded 504.
- Unsafe methods are not retried by default.
- Open circuit rejects quickly and recovery is tested.

## Phase 5 — Observability (Weeks 9–10)

Deliverable: Operators can understand gateway behavior.

Tasks:
- [ ] Add Prometheus metrics with bounded labels.
- [ ] Add dashboards for traffic, latency, errors, rate limiting.
- [ ] Add OpenTelemetry tracing.
- [ ] Add request ID correlation across gateway and example upstream.
- [ ] Add log redaction tests.
- [ ] Add Docker Compose monitoring profile.

Exit criteria:
- A request can be traced by request ID.
- Dashboard shows request rate, p95 latency, status classes, and upstream failures.
- No high-cardinality or secret-bearing labels.

## Phase 6 — Release hardening (Weeks 11–12)

Deliverable: Public v0.1 release candidate.

Tasks:
- [ ] Add integration and security test workflows.
- [ ] Run `go test -race ./...`.
- [ ] Run `govulncheck` and dependency review.
- [ ] Add k6/vegeta scenarios.
- [ ] Compare direct upstream vs gateway baseline.
- [ ] Document test machine and results.
- [ ] Add deployment guide and backup/restore notes.
- [ ] Add architecture diagram and demo recording.
- [ ] Tag `v0.1.0`.

Exit criteria:
- Fresh clone setup works from documentation.
- CI is green.
- Known limitations are documented.
- Benchmark is reproducible and honestly reported.

## Suggested weekly cadence

- 1 session: read/learn the concept and write a short design note.
- 2–3 sessions: implement one vertical slice.
- 1 session: tests, code review, docs, and issue cleanup.
- At the end of each week: record what works, what failed, and the next smallest task.

## First 10 GitHub issues

1. `chore: initialize Go module and repository structure`
2. `feat(config): load and validate gateway configuration`
3. `feat(proxy): route requests to configured upstreams`
4. `feat(middleware): add request ID and structured access logs`
5. `feat(server): implement graceful shutdown and health endpoints`
6. `test(proxy): add integration tests with two upstreams`
7. `feat(auth): implement API-key generation and verification`
8. `feat(storage): add PostgreSQL migrations and API-key repository`
9. `feat(ratelimit): implement token bucket algorithm`
10. `feat(ratelimit): add atomic Redis-backed limiter`

## What to learn in parallel

- Go: interfaces, context cancellation, `net/http`, `httputil`, race detector, pprof.
- Networking: HTTP semantics, reverse proxies, TLS, connection pooling, DNS.
- Distributed systems: consistency, atomicity, clocks, failure modes, idempotency.
- Databases: indexes, transactions, migrations, connection pools.
- Security: JWT validation, secret handling, SSRF, proxy trust boundaries.
- Operations: metrics, tracing, load testing, Linux process/network basics.
