# Contributing to Sentinel

Thanks for considering a contribution.

## Development prerequisites

- Go stable (use the version pinned in `go.mod` / CI).
- Git.
- Docker Engine and Docker Compose.
- Make (optional but recommended).

## Local setup

```bash
git clone https://github.com/<your-username>/sentinel.git
cd sentinel
cp .env.example .env
docker compose up -d postgres redis
go test ./...
```

Commands are targets to implement as the repository is built. Keep this guide synchronized with the actual Makefile.

## Workflow

1. Open or select a GitHub issue.
2. Create a focused branch: `feat/rate-limit-token-bucket`.
3. Keep changes small and testable.
4. Run formatting, tests, race checks, and static analysis.
5. Open a pull request using the template.
6. Explain design decisions and trade-offs.
7. Update docs and tests when behavior changes.

## Code standards

- Use `context.Context` for cancellation and deadlines.
- Return errors with useful context; do not panic for normal failures.
- Avoid global mutable state.
- Keep secrets out of logs and test snapshots.
- Bound retries, payload sizes, and goroutine lifetimes.
- Add tests for both expected behavior and failure paths.
- Prefer standard library features unless a dependency clearly improves safety or maintainability.

## Required checks

```bash
gofmt -w .
go vet ./...
go test ./...
go test -race ./...
go build ./...
go run golang.org/x/vuln/cmd/govulncheck@latest ./...
```

Or run `make check` and `make vuln` from the repository root.

## Pull request checklist

- [ ] Scope is focused and linked to an issue.
- [ ] Tests added or updated.
- [ ] Formatting and checks pass.
- [ ] Error and failure behavior documented.
- [ ] No secrets, credentials, or personal data added.
- [ ] Metrics use bounded labels.
- [ ] Documentation updated.
