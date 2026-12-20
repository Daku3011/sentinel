# Sentinel

**A developer-first API security and reliability gateway.**

Sentinel is a self-hostable reverse proxy that sits in front of HTTP services and applies consistent traffic policies: authentication, rate limiting, request controls, resilience, and observability.

> Status: Planning / pre-MVP  
> Initial implementation: Go + Redis + PostgreSQL  
> Primary goal: Build a well-tested, measurable infrastructure project—not a collection of integrations.

## Why Sentinel?

Applications often implement authentication, rate limits, request logging, and resilience separately. Sentinel centralizes these cross-cutting controls at the edge of an application.

## MVP scope

1. HTTP reverse proxy with configurable upstream routes.
2. API-key authentication (hashed keys) and JWT validation.
3. Redis-backed per-key / per-route rate limiting.
4. Request IDs, structured access logs, Prometheus metrics.
5. Timeouts, bounded retries for safe requests, and circuit breaker.
6. PostgreSQL-backed control-plane configuration.
7. Docker Compose local development and a reproducible load-test suite.

## Non-goals for the first release

- Kubernetes operator or service mesh.
- Full WAF / signature-based threat detection.
- Automatic AI security decisions.
- Multi-region global traffic management.
- Kafka/Redpanda before a measured need exists.
- A plugin marketplace or complex multi-tenant SaaS billing.

## Repository layout

```text
sentinel/
├── cmd/
│   ├── sentinel/              # Gateway process entry point
│   └── sentinelctl/           # Optional CLI, later milestone
├── internal/
│   ├── config/
│   ├── controlplane/
│   ├── gateway/
│   ├── middleware/
│   ├── auth/
│   ├── ratelimit/
│   ├── resilience/
│   ├── telemetry/
│   ├── storage/
│   └── testutil/
├── migrations/
├── configs/
├── deploy/
│   └── docker/
├── docs/
├── examples/
├── scripts/
├── tests/
│   ├── integration/
│   └── load/
├── web/                       # Dashboard, added after gateway API stabilizes
├── .github/workflows/
├── Makefile
├── go.mod
├── README.md
├── PRD.md
├── TECH.md
├── ROADMAP.md
├── API.md
└── CONTRIBUTING.md
```

## Quick-start target

The commands below are the intended developer experience; they become valid as the implementation lands.

```bash
git clone https://github.com/<your-username>/sentinel.git
cd sentinel
cp .env.example .env
docker compose up --build
```

Expected local endpoints:
- Gateway: `http://localhost:8080`
- Control API: `http://localhost:8081`
- Prometheus metrics: `http://localhost:9090/metrics` (final port/path may be configured)
- Example upstream: `http://localhost:9000`

Do not expose the control API or metrics endpoint publicly without authentication and network restrictions.

## Build philosophy

- Start with one Go binary and clear internal package boundaries.
- Keep the data plane (request path) fast and predictable.
- Keep configuration and administration off the hot path.
- Prefer explicit, bounded behavior over clever automation.
- Measure before optimizing; publish benchmark methodology and hardware.
- Never claim performance or security guarantees without reproducible tests.

See [PRD.md](PRD.md), [TECH.md](TECH.md), [ROADMAP.md](ROADMAP.md), and [API.md](API.md).
