# Sentinel — Product Requirements Document (PRD)

**Version:** 0.1  
**Status:** Draft for implementation  
**Product type:** Self-hostable API gateway / reliability layer

## 1. Product summary

Sentinel is a lightweight, developer-first HTTP gateway placed in front of one or more backend services. It provides a single enforcement point for API authentication, rate limiting, traffic controls, resilience, and operational visibility.

The first release is an engineering-focused single-region deployment. It should be easy to run locally, understandable from its documentation, and verifiable through automated tests.

## 2. Problem

Teams repeatedly implement cross-cutting API concerns in individual services. This creates inconsistent policy, duplicated code, and limited visibility across services. Small teams also need practical controls without adopting a large gateway platform.

## 3. Target users

- Backend developers operating multiple HTTP services.
- Small engineering teams that need centralized API controls.
- Students and engineers learning production backend / infrastructure design.
- Self-hosters who want a transparent, inspectable gateway.

## 4. User stories

### Gateway operator
- As an operator, I can define a route from a public path to an upstream service.
- I can enable authentication and choose an API-key or JWT policy per route.
- I can set rate limits by key, route, and time window.
- I can set upstream timeouts and retry rules.
- I can see request volume, latency, status codes, and policy rejections.
- I can disable or update a route without rebuilding the binary.

### API consumer
- As an API consumer, I can send a valid credential and reach the configured upstream.
- I receive a consistent `401` for missing/invalid credentials and `429` for rate-limit rejection.
- I receive a request ID that can be supplied to the operator for troubleshooting.

### Developer
- As a developer, I can run the complete stack locally with Docker Compose.
- I can run unit, integration, race, and load tests.
- I can inspect OpenAPI documentation and understand the configuration model.

## 5. Product goals and success criteria

The initial release is successful when:

1. A user can configure at least two upstream routes.
2. API-key authentication rejects missing, invalid, revoked, and expired keys.
3. Rate limits are enforced across two gateway instances using Redis.
4. Redis failure behavior is explicit and configurable (`on_redis_error`: `fail_closed` returning `503` is the default for protected routes; `fail_open` is opt-in per route).
5. Timeouts and circuit breaker behavior are covered by deterministic tests.
6. Every proxied request has a request ID and structured access log.
7. Prometheus metrics expose request count, duration, upstream outcome, and policy rejections.
8. CI runs formatting, vet, unit tests, race tests, build, and `govulncheck`.
9. A benchmark report records environment, workload, baseline, and results.
10. Documentation lets a new developer run the project without private setup knowledge.

## 6. Scope and priorities

### P0 — required for MVP
- HTTP reverse proxy.
- Static file-based route configuration for initial boot.
- Control API for route and credential management (can follow static config).
- API-key authentication with hashed secret storage.
- JWT verification with explicit algorithm allowlist and issuer/audience validation.
- Redis-backed rate limiter.
- Request ID and structured logs.
- Prometheus metrics.
- Upstream timeout, safe retry rules, and per-upstream circuit breaker.
- Health and readiness endpoints.
- Docker Compose and CI.
- Unit and integration tests.

### P1 — after core MVP
- Admin dashboard.
- OpenTelemetry traces.
- Per-route policy editor and audit log.
- CLI for key / route administration.
- Push-based or file-watched config reload (beyond MVP periodic snapshot polling).

### P2 — only after user validation
- Anomaly detection and alert rules.
- Additional auth providers / OIDC.
- Distributed event pipeline.
- Kubernetes deployment / operator.
- Multi-region routing.
- Plugin system.

## 7. Functional requirements

### FR-01 Routing
- Match requests by host and path prefix.
- Forward to configured upstream.
- Preserve required headers and support configurable header allow/strip lists.
- Prevent open-proxy behavior: only configured upstreams are routable.
- Define path rewrite semantics and test edge cases.

### FR-02 Authentication
- API keys are generated using cryptographically secure randomness.
- Display the raw key only once at creation.
- Store only a keyed digest using HMAC-SHA-256 with a versioned server-side pepper (`pepper_id`). Because keys contain at least 256 bits of CSPRNG entropy, a fast keyed digest prevents brute-force reversal without adding password-KDF latency to the hot path.
- Compare hashes in constant time where applicable.
- Support expiry, revocation, scopes, and last-used metadata. Routes may declare `required_scopes`, returning `403 Forbidden` when an authenticated credential lacks a required scope.
- JWT validation must pin accepted algorithms and validate issuer, audience, expiry, and not-before claims. Never accept `none`.

### FR-03 Rate limiting
- Start with a token-bucket algorithm.
- Use Redis atomic operations (Lua script or equivalent transaction) so concurrent gateway instances cannot race.
- Key authenticated traffic by credential ID + route ID; anonymous routes (`auth.mode: "none"`) key by trusted-proxy client IP or route-wide bucket as configured.
- Return `429` with required `Retry-After` header where a reliable value can be calculated, and include `RateLimit-Limit`, `RateLimit-Remaining`, and `RateLimit-Reset` when available.
- Default to `fail_closed` (`503`) on Redis outage for protected routes; allow opt-in `fail_open` per route and expose a metric for limiter errors.

### FR-04 Resilience
- Enforce total request deadline and upstream response-header timeout.
- Retry only explicitly safe methods by default (GET, HEAD, OPTIONS) and only on configured transient failures.
- Use exponential backoff with jitter and a strict maximum attempt count.
- Do not retry requests after response bytes have been sent to the client.
- Circuit breaker has closed/open/half-open states, bounded probes, and observable transitions.

### FR-05 Observability
- Generate or validate a request ID; never trust an arbitrary client ID without sanitization.
- Emit structured logs without credentials, authorization headers, or sensitive bodies.
- Metrics: requests total, request duration histogram, upstream errors, auth failures, rate-limit rejections, circuit state, Redis errors.
- Avoid unbounded metric labels such as raw path, user ID, API key, or request ID.

### FR-06 Administration
- Admin endpoints are not exposed on the public data-plane listener by default.
- Admin API requires authentication and should bind to localhost/private interface by default.
- Route changes are validated before activation.
- Configuration changes are auditable.

## 8. Non-functional requirements

- Security: least privilege, secure defaults, no secrets in logs, bounded input sizes.
- Reliability: bounded retries, deadlines, graceful shutdown, health/readiness checks.
- Performance: establish a baseline before optimization; no unsubstantiated throughput target.
- Maintainability: clear package boundaries, interfaces only where they help testing or substitution.
- Portability: Linux/macOS development; containerized deployment.
- Accessibility: dashboard should be keyboard usable and readable.

## 9. Error behavior

| Condition | Response |
|---|---|
| Missing/invalid credential | `401 Unauthorized` |
| Authenticated but insufficient scope | `403 Forbidden` |
| Rate limit exceeded | `429 Too Many Requests` |
| No matching route | `404 Not Found` |
| Invalid gateway configuration | Reject update; preserve last known-good config |
| Upstream timeout | `504 Gateway Timeout` |
| Upstream unavailable / open circuit | `503 Service Unavailable` |
| Gateway internal failure | `500 Internal Server Error` |

Responses should use a consistent JSON error envelope with a request ID, without leaking internal details.

## 10. Out of scope and risks

- Sentinel is not a full WAF, DDoS mitigation network, or replacement for cloud edge protection.
- IP-based controls are not identity; NAT and proxies affect attribution.
- Redis outage policy is a security/availability trade-off.
- JWT key rotation and clock skew need explicit handling.
- Gateway becomes a critical dependency; deployment and rollback procedures matter.
- Benchmark results depend heavily on hardware, network, payload size, and upstream behavior.

## 11. MVP acceptance checklist

- [ ] `GET /healthz` and `/readyz` work as specified.
- [ ] Two configured routes proxy to separate upstreams.
- [ ] API key create/list/revoke flow works; raw key is not persisted.
- [ ] JWT validation rejects invalid algorithm, issuer, audience, expiry, and signature.
- [ ] Redis-backed rate limiting works across two gateway processes.
- [ ] `429` responses include `Retry-After` and documented `RateLimit-*` headers; Redis outage follows configured `on_redis_error` policy (`fail_closed` default).
- [ ] Upstream timeout produces `504`.
- [ ] Retry behavior is tested for safe and unsafe methods.
- [ ] Circuit breaker transitions (`closed` → `open` → `half_open` → `closed`) are tested and open circuit returns `503`.
- [ ] Logs contain request ID but no secrets.
- [ ] Metrics avoid high-cardinality labels.
- [ ] Graceful shutdown drains in-flight requests within a configured deadline.
- [ ] CI (including `govulncheck`) passes and a reproducible benchmark report is published.
