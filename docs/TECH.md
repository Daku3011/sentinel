# Sentinel — Technical Design

**Version:** 0.1  
**Status:** Proposed architecture

## 1. Architectural principles

1. The request path must remain small, bounded, and observable.
2. The data plane should not query PostgreSQL for every request.
3. Control-plane changes are validated and published as immutable snapshots.
4. Redis is used for shared rate-limit state, not as the primary configuration database.
5. Start as a modular monolith. Split services only when operational evidence justifies it.
6. Every external dependency must have a timeout and defined failure behavior.

## 2. High-level architecture

```text
                       CONTROL PLANE
  Admin / CLI ---> Control API ---> PostgreSQL
                         |               |
                         |        routes, policies,
                         |        credential metadata,
                         |        audit events
                         v
                 validated config snapshot
                         |
                         v
                       DATA PLANE
 Client ---> Listener ---> Request ID ---> Route matcher
                              |                 |
                              v                 v
                         Auth policy ---> Rate limiter (Redis)
                                               |
                                               v
                                        Resilience policy
                                               |
                                               v
                                         Reverse proxy
                                               |
                                          Upstream API

 Telemetry: structured logs + Prometheus metrics + OpenTelemetry traces
```

## 3. Technology choices

| Layer | Choice | Reason |
|---|---|---|
| Main language | Go | Networking, concurrency, single deployable binary |
| HTTP server/proxy | `net/http`, `httputil.ReverseProxy` | Standard library, mature primitives |
| Config validation | Go structs + validation | Explicit and testable |
| Primary database | PostgreSQL | Durable routes, credentials metadata, audit |
| Cache/shared state | Redis | Atomic shared rate-limit state |
| DB access | `pgx` | Direct PostgreSQL driver with good control |
| Migrations | `golang-migrate` or `goose` | Versioned schema changes; choose one |
| Metrics | Prometheus client | Standard operational metrics |
| Tracing | OpenTelemetry | Vendor-neutral distributed tracing |
| Dashboard | Next.js + TypeScript | Familiar frontend stack; defer until APIs settle |
| Local environment | Docker Compose | Reproducible dependencies |
| Load testing | k6 or vegeta | Repeatable traffic profiles |
| CI | GitHub Actions | Format, test, race, build, security checks |

Do not introduce Kafka, Kubernetes, service mesh, or a microservice split in the first milestone.

## 4. Runtime processes and ports

Suggested local defaults:

| Process | Port | Exposure |
|---|---:|---|
| Public gateway | 8080 | Client-facing |
| Admin/control API | 8081 | Local/private only |
| Prometheus metrics | 9090 | Private monitoring network |
| Example upstream A | 9001 | Internal Docker network |
| Example upstream B | 9002 | Internal Docker network |
| PostgreSQL | 5432 | Local development only |
| Redis | 6379 | Local development only |

In production, place admin and metrics listeners on a private network or localhost. Never publish them to the public internet by default.

## 5. Repository/package design

```text
cmd/sentinel/main.go
internal/config/
  config.go
  validate.go
internal/gateway/
  server.go
  router.go
  proxy.go
internal/auth/
  authenticator.go
  apikey.go
  jwt.go
internal/ratelimit/
  limiter.go
  token_bucket.go
  redis_store.go
internal/resilience/
  timeout.go
  retry.go
  circuit_breaker.go
internal/controlplane/
  handlers.go
  service.go
internal/storage/
  postgres.go
  repositories.go
internal/telemetry/
  metrics.go
  logging.go
  tracing.go
migrations/
configs/
tests/integration/
tests/load/
```

Avoid a package per tiny helper. Keep business rules testable without HTTP handlers or database access.

## 6. Request lifecycle

1. Accept request on public listener.
2. Assign a request ID; validate/sanitize any incoming trusted ID.
3. Match route using host and path rules.
4. Apply request-size and header limits.
5. Authenticate according to route policy.
6. Resolve credential identity and scopes.
7. Apply rate limit using a stable internal identity (credential ID + route ID).
8. Apply circuit-breaker admission check.
9. Forward through reverse proxy with configured timeout and safe retry policy.
10. Record status, duration, upstream outcome, and policy outcome.
11. Return response with request ID.

Do not log raw API keys, JWTs, cookies, authorization headers, or request bodies by default.

## 7. Configuration model

Initial static config example:

```yaml
server:
  listen: "0.0.0.0:8080"
  read_header_timeout: 5s
  idle_timeout: 60s
  max_header_bytes: 1048576

admin:
  listen: "127.0.0.1:8081"

redis:
  address: "redis:6379"
  password: "${REDIS_PASSWORD}"
  db: 0
  timeout: 500ms

routes:
  - id: "catalog"
    host: ""
    path_prefix: "/api/catalog"
    upstream: "http://catalog:9001"
    strip_prefix: true
    auth:
      mode: "api_key"
    rate_limit:
      enabled: true
      capacity: 100
      refill_per_second: 10
    timeout: 3s
    retries:
      max_attempts: 2
      methods: ["GET", "HEAD"]
```

The example is illustrative. Validate every field, reject unknown or unsafe upstream schemes, and prevent arbitrary upstream selection from client input.

## 8. Authentication design

### API keys
- Generate at least 32 random bytes using `crypto/rand`.
- Encode for convenient copy/paste (base64url or hex).
- Store a key prefix for lookup and a keyed digest for verification.
- Keep the pepper in an environment secret or secret manager, not in the database.
- Return the raw key only at creation.
- Store metadata: ID, prefix, digest, owner, scopes, expiry, revoked timestamp, created timestamp, last-used timestamp.
- Rate-limit key creation and protect admin endpoints.

### JWT
- Use a maintained Go JWT library.
- Pin accepted signing algorithms in server configuration.
- Validate signature, `iss`, `aud`, `exp`, and `nbf`.
- Define clock-skew tolerance.
- Support key rotation through configured JWKS or explicit key sets in a later phase.
- Never trust claims before signature validation.

## 9. Rate-limiting design

Start with a token bucket.

State per key:
- current token count
- last refill timestamp

For capacity `C`, refill rate `R`, elapsed time `Δt`:

`tokens = min(C, previous_tokens + R * Δt)`

Allow a request if tokens are at least 1, then subtract 1.

Use a Redis Lua script to read/update state atomically. Use Redis server time where practical to reduce clock skew between gateway instances. Set TTL so inactive buckets expire.

Key format should use internal IDs, for example:
`sentinel:rl:v1:<route_id>:<credential_id>`

Do not use raw API keys as Redis keys. Decide how anonymous traffic is identified; IP-based limits should account for trusted proxy configuration.

Failure mode:
- Default recommendation for authenticated protected routes: fail closed when Redis is unavailable, returning `503` rather than silently removing the limit.
- Allow an explicit per-route fail-open option only when the operator accepts the risk.
- Export `sentinel_ratelimit_backend_errors_total`.

## 10. Resilience design

### Timeouts
Set an overall request deadline and upstream-specific timeout. Configure transport connection, TLS handshake, response-header, and idle connection timeouts.

### Retries
- Default to GET, HEAD, OPTIONS only.
- Retry only selected transient errors/statuses.
- Use exponential backoff with jitter.
- Enforce max attempts and total deadline.
- Do not retry after response headers/body are committed.
- Do not retry arbitrary POST requests unless a reliable idempotency contract is implemented and documented.

### Circuit breaker
States: CLOSED → OPEN → HALF_OPEN → CLOSED.
- CLOSED: requests pass; failures counted.
- OPEN: reject quickly with `503`.
- HALF_OPEN: allow a small number of probes.
- Success closes; failure reopens.
- Configure thresholds and reset interval.
- Keep state per upstream (initially process-local); document that a multi-instance breaker is not globally coordinated in MVP.

## 11. Data model

Initial PostgreSQL tables:

### `routes`
- `id` UUID primary key
- `name` text unique
- `host` text nullable
- `path_prefix` text
- `upstream_url` text
- `enabled` boolean
- `config_json` JSONB
- `created_at`, `updated_at`

### `api_keys`
- `id` UUID primary key
- `prefix` text indexed
- `secret_digest` bytea
- `owner_label` text
- `scopes` text[]
- `expires_at` timestamptz nullable
- `revoked_at` timestamptz nullable
- `last_used_at` timestamptz nullable
- `created_at`

### `audit_events`
- `id` UUID primary key
- `actor` text
- `action` text
- `resource_type` text
- `resource_id` text
- `metadata` JSONB (redacted)
- `created_at`

Do not persist full request bodies or credentials in audit events.

## 12. Control API (proposed)

- `GET /admin/v1/routes`
- `POST /admin/v1/routes`
- `GET /admin/v1/routes/{id}`
- `PATCH /admin/v1/routes/{id}`
- `DELETE /admin/v1/routes/{id}` (or disable first)
- `POST /admin/v1/keys`
- `GET /admin/v1/keys`
- `POST /admin/v1/keys/{id}/revoke`
- `GET /admin/v1/audit-events`
- `GET /healthz`
- `GET /readyz`
- `GET /metrics` on private listener

Admin API authentication is mandatory before remote access is supported. Initial development can bind to loopback and use a local admin token.

## 13. Observability

Suggested metrics:
- `sentinel_requests_total{route,method,status_class}`
- `sentinel_request_duration_seconds{route,method}`
- `sentinel_upstream_errors_total{route,reason}`
- `sentinel_auth_failures_total{route,reason}`
- `sentinel_rate_limit_rejections_total{route}`
- `sentinel_rate_limit_backend_errors_total`
- `sentinel_circuit_breaker_state{upstream}`

Use bounded labels. Never label metrics with raw path, request ID, API key, user ID, or arbitrary client input.

Structured log fields:
- timestamp, level, request_id, route_id, method, status, duration_ms, upstream, outcome.
Redact secrets and sensitive headers.

## 14. Security checklist

- [ ] No open proxy; upstreams only from trusted configuration.
- [ ] Admin API isolated and authenticated.
- [ ] API keys are never stored in plaintext.
- [ ] JWT algorithm allowlist and claim validation.
- [ ] TLS verification enabled; no insecure skip-verify in production.
- [ ] Request body/header size limits.
- [ ] Header forwarding allowlist / hop-by-hop header handling.
- [ ] Trusted proxy list for client IP extraction.
- [ ] SSRF protections and private-network upstream policy.
- [ ] Secrets supplied outside source control.
- [ ] Dependency scanning and pinned/reviewed dependencies.
- [ ] Logs and metrics do not leak secrets.
- [ ] Graceful shutdown and bounded resource usage.

## 15. Test strategy

### Unit
- Route matching and path rewrite.
- API-key hashing / expiry / revocation.
- JWT algorithm and claim validation.
- Token-bucket math and Redis script behavior.
- Retry eligibility and jitter bounds.
- Circuit-breaker state transitions.
- Redaction and metric label constraints.

### Integration
- Gateway to two test upstreams.
- Two gateway instances sharing Redis.
- PostgreSQL repository and migrations.
- Redis unavailable.
- Slow and failing upstream.
- Admin route update and validation.

### Security
- Invalid and expired credentials.
- Path traversal / malformed URL cases.
- Header spoofing and forwarded-IP handling.
- Oversized request.
- Open-proxy / SSRF attempts.
- JWT algorithm confusion tests.

### Load
- Baseline no-auth proxy.
- API-key auth only.
- Redis rate limit enabled.
- Mixed route traffic.
- Failure / recovery profile.

Report CPU, memory, OS, Go version, Redis/PostgreSQL versions, test tool, payload size, duration, concurrency, warm-up, and p50/p95/p99. Compare against a direct-upstream baseline.

## 16. Deployment

First deployment:
- One Linux VM / EC2 instance.
- Docker Compose for Sentinel, Redis, PostgreSQL, and example upstreams.
- TLS terminated by a trusted reverse proxy or load balancer.
- Private admin/metrics network.
- Persistent volumes and tested backups.
- Health checks and restart policy.
- Secrets from environment or a cloud secret manager.

Before public deployment:
- Threat model and security review.
- Firewall rules and least-privilege IAM.
- Database backup/restore test.
- Key rotation and revocation procedure.
- Resource limits and alerting.
- Rollback procedure.

## 17. Architecture decision records (ADRs)

### ADR-001: Go for the data plane
Decision: Use Go and the standard HTTP stack.
Reason: Concurrency and networking are central learning goals; standard library reduces dependency surface.
Trade-off: The developer must learn Go conventions and profiling.

### ADR-002: Modular monolith first
Decision: One gateway process with internal packages.
Reason: A distributed control plane would add operational complexity before product-market or scale evidence.
Revisit when independent scaling or ownership requires it.

### ADR-003: Redis for distributed rate limits
Decision: Use atomic Redis operations for shared bucket state.
Reason: Multiple gateway instances must enforce a shared limit.
Trade-off: Redis becomes a dependency; outage policy must be explicit.

### ADR-004: No Kafka in MVP
Decision: Do not introduce a streaming platform initially.
Reason: Request metrics and structured logs do not require a durable event bus in the first version.
Revisit if asynchronous analytics, audit delivery, or event consumers justify it.
