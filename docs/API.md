# Sentinel — API Contract (Initial Proposal)

This document describes intended endpoints. It is not an implementation claim. Keep this contract synchronized with the code and generate an OpenAPI specification once handlers stabilize.

## 1. Public data-plane behavior

### Proxy route
The gateway forwards requests matching configured host/path rules. Authentication and rate-limit policies are attached to the route.

### Standard response headers
- `X-Request-ID`: server-generated correlation identifier.
- `Retry-After`: required on `429 Too Many Requests` when a refill wait time can be calculated.
- `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`: returned on allowed and `429` responses when Redis provides bucket metadata.

### Error envelope

```json
{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Request limit exceeded",
    "request_id": "req_..."
  }
}
```

Canonical error codes:
- `invalid_request` (`400`)
- `unauthorized` (`401`)
- `forbidden` (`403`)
- `route_not_found` (`404`)
- `conflict` (`409`)
- `rate_limit_exceeded` (`429`)
- `internal_error` (`500`)
- `upstream_unavailable` (`503`)
- `rate_limit_unavailable` (`503`, when `on_redis_error` is `fail_closed`)
- `upstream_timeout` (`504`)

Do not return stack traces, internal hostnames, secrets, or raw upstream diagnostics.

## 2. Health and metrics endpoints

Health checks listen on the private admin listener (`:8081`) by default and can optionally be enabled on the public listener (`:8080`) behind network restrictions for load-balancer probes.

### `GET /healthz`
Liveness check. Returns `200` when the process is alive. It should not fail merely because Redis or PostgreSQL is temporarily unavailable.

### `GET /readyz`
Readiness check. Returns `200` only when the dependencies required for the configured serving mode are ready; otherwise returns `503`.

### `GET /metrics`
Prometheus scrape endpoint served strictly on the private metrics listener (`:9090`).

## 3. Admin API

Admin API listens on the private listener (`:8081`) and requires administrator authentication.

### `GET /admin/v1/routes`
List configured routes. Returns `200`.

### `POST /admin/v1/routes`
Create a route. Returns `201` on success, `400` on invalid input, or `409` if `name` already exists.

Example request (field names match `TECH.md` YAML and `routes.config_json`):

```json
{
  "name": "catalog",
  "host": "",
  "path_prefix": "/api/catalog",
  "upstream_url": "http://catalog:9001",
  "strip_prefix": true,
  "enabled": true,
  "auth": {
    "mode": "api_key",
    "required_scopes": ["catalog:read"]
  },
  "rate_limit": {
    "enabled": true,
    "capacity": 100,
    "refill_per_second": 10,
    "on_redis_error": "fail_closed"
  },
  "timeout_ms": 3000,
  "retries": {
    "max_attempts": 2,
    "methods": ["GET", "HEAD"]
  },
  "circuit_breaker": {
    "enabled": true,
    "failure_threshold": 5,
    "reset_timeout_ms": 30000,
    "half_open_probes": 1
  }
}
```

When `auth.mode` is `"jwt"`, include the `auth.jwt` object:

```json
{
  "mode": "jwt",
  "required_scopes": ["catalog:read"],
  "jwt": {
    "issuer": "https://auth.example.com",
    "audience": "sentinel-api",
    "algorithms": ["RS256"],
    "clock_skew_seconds": 30
  }
}
```

Validation:
- `name` must be unique.
- `upstream_url` scheme must be allowed (`http`/`https`); reject arbitrary client-controlled upstreams.
- `path_prefix` must be valid.
- `auth.mode` must be `"none"`, `"api_key"`, or `"jwt"`; when `"jwt"`, `issuer`, `audience`, and non-empty `algorithms` (excluding `"none"`) are required.
- `rate_limit.capacity` and `refill_per_second` must be positive and bounded; `on_redis_error` must be `"fail_closed"` (default) or `"fail_open"`.
- `retries.methods` must not permit unsafe methods by default; `timeout_ms` and `max_attempts` must be bounded.
- Invalid updates must not replace last known-good configuration.

### `GET /admin/v1/routes/{id}`
Get route details. Returns `200` or `404`.

### `PATCH /admin/v1/routes/{id}`
Update allowed route fields. Validate the complete resulting configuration before incrementing `version` and activating. Returns `200`, `400`, `404`, or `409`.

### `DELETE /admin/v1/routes/{id}`
Prefer soft-disable (`enabled: false`) before deletion so operators can recover configuration. Returns `204` or `404`.

## 4. API-key management

### `POST /admin/v1/keys`
Create an API key. Returns `201` (or `400` on invalid input).

Example request:

```json
{
  "owner_label": "local-development",
  "scopes": ["catalog:read"],
  "expires_at": "2027-01-31T00:00:00Z"
}
```

Example response (raw secret returned only once; format `sn_<env>_<prefix>.<secret>`):

```json
{
  "id": "uuid",
  "prefix": "sn_live_ab12cd34",
  "api_key": "sn_live_ab12cd34.<secret>",
  "scopes": ["catalog:read"],
  "expires_at": "2027-01-31T00:00:00Z"
}
```

The raw key must never be returned again by list or detail endpoints.

### `GET /admin/v1/keys`
List metadata only: ID, prefix, owner label, scopes, expiry, revoked state, created and last-used timestamps (never `secret_digest` or raw key). Returns `200`.

### `POST /admin/v1/keys/{id}/revoke`
Revoke a credential. Returns `204` on success or `404` if not found. Revocation takes effect immediately on the handling instance via cache eviction, and within the configured auth-cache TTL (target: ≤5–10s) across other instances, or immediately if querying PostgreSQL directly.

## 5. Audit events

### `GET /admin/v1/audit-events`
List redacted administrative audit events (actor, action, resource type/ID, redacted metadata, timestamp). Supports bounded pagination query parameters (`limit`, `cursor`). Returns `200`.

## 6. Status codes

- `200`: successful read/update.
- `201`: created.
- `204`: successful deletion/revocation with no body.
- `400`: invalid input.
- `401`: missing/invalid admin or client credential.
- `403`: insufficient scope/permission.
- `404`: resource or route not found.
- `409`: conflict.
- `429`: rate limit exceeded.
- `500`: unexpected internal failure.
- `503`: dependency unavailable / circuit open.
- `504`: upstream timeout.

## 7. Compatibility

- Prefix new endpoints with `/v1`.
- Avoid silently changing response field meaning.
- Document breaking changes in release notes.
- Add contract tests for public error envelopes and admin endpoints.
