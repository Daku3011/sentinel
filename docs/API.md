# Sentinel — API Contract (Initial Proposal)

This document describes intended endpoints. It is not an implementation claim. Keep this contract synchronized with the code and generate an OpenAPI specification once handlers stabilize.

## 1. Public data-plane behavior

### Proxy route
The gateway forwards requests matching configured host/path rules. Authentication and rate-limit policies are attached to the route.

### Standard response headers
- `X-Request-ID`: server-generated correlation identifier.
- `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`: optional standard rate-limit metadata when available.
- `Retry-After`: returned for rate-limit rejection where calculated.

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

Do not return stack traces, internal hostnames, secrets, or raw upstream diagnostics.

## 2. Health endpoints

### `GET /healthz`
Liveness check. Returns 200 when the process is alive. It should not fail merely because Redis or PostgreSQL is temporarily unavailable.

### `GET /readyz`
Readiness check. Returns 200 only when the dependencies required for the configured serving mode are ready.

## 3. Admin API

Admin API listens on a private listener and requires administrator authentication.

### `GET /admin/v1/routes`
List configured routes.

### `POST /admin/v1/routes`

Example request:

```json
{
  "name": "catalog",
  "path_prefix": "/api/catalog",
  "upstream_url": "http://catalog:9001",
  "enabled": true,
  "auth": { "mode": "api_key" },
  "rate_limit": {
    "enabled": true,
    "capacity": 100,
    "refill_per_second": 10
  },
  "timeout_ms": 3000
}
```

Validation:
- Name must be unique.
- Upstream scheme must be allowed.
- Path prefix must be valid.
- Rate-limit values must be positive and bounded.
- Retry policy must not permit unsafe defaults.
- Invalid updates must not replace last known-good configuration.

### `GET /admin/v1/routes/{id}`
Get route details.

### `PATCH /admin/v1/routes/{id}`
Update allowed route fields. Validate the complete resulting configuration before activation.

### `DELETE /admin/v1/routes/{id}`
Prefer soft-disable or explicit disable before deletion so operators can recover configuration.

## 4. API-key management

### `POST /admin/v1/keys`

Example request:

```json
{
  "owner_label": "local-development",
  "scopes": ["catalog:read"],
  "expires_at": "2027-01-31T00:00:00Z"
}
```

Example response (raw secret returned only once):

```json
{
  "id": "uuid",
  "prefix": "sn_live_ab12",
  "api_key": "sn_live_ab12.<secret>",
  "scopes": ["catalog:read"],
  "expires_at": "2027-01-31T00:00:00Z"
}
```

The raw key must never be returned again by list or detail endpoints.

### `GET /admin/v1/keys`
List metadata only: ID, prefix, owner label, scopes, expiry, revoked state, created and last-used timestamps.

### `POST /admin/v1/keys/{id}/revoke`
Revoke a credential. Revocation should become effective according to the documented cache invalidation policy.

## 5. Status codes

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

## 6. Compatibility

- Prefix new endpoints with `/v1`.
- Avoid silently changing response field meaning.
- Document breaking changes in release notes.
- Add contract tests for public error envelopes and admin endpoints.
