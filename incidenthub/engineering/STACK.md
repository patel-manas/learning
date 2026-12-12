# Technology choices
| Layer | Choice | Why / alternatives |
|---|---|---|
| UI | React + TypeScript + Vite | Familiar, minimal UI; no SSR requirement initially |
| Backend | Go, net/http then chi if useful | Explicit lifecycle and low framework overhead |
| Database | PostgreSQL, pgx, sqlc | Transactions and typed SQL; compare ORM trade-offs |
| Migrations | goose or golang-migrate | Versioned SQL; choose one in implementation |
| Cache | Redis | TTL and shared cache; compare local cache |
| Queue | PostgreSQL outbox first, Kafka later | Learn durability and partitioning only when needed |
| Workflow | Temporal Go SDK | Durable timers; compare DB scheduler |
| Identity | OIDC provider, e.g. Keycloak locally | Avoid implementing passwords |
| Telemetry | slog, OpenTelemetry, Prometheus, Grafana, Tempo, Loki | Correlated signals |
| Testing | Go test, race, fuzz, Testcontainers, k6, Toxiproxy | Reproducible correctness and failures |
| AI | Go HTTP adapter, pgvector | Provider-neutral, tenant-filtered retrieval |
| Deployment | Docker Compose, kind, Terraform/AWS optional | Local-first, cost control |
| CI | GitHub Actions | Test, lint, scan, build, release |
Pin supported versions and image digests at implementation time; do not assume latest is compatible. No paid cloud resources without explicit approval.
## Proposed layout
backend/cmd/api, backend/cmd/worker, backend/internal/{incidents,identity,catalog,alerts,status,platform}, backend/migrations, backend/tests; frontend/src; infrastructure; observability; load-tests; chaos-tests. Create actual code directories when needed.