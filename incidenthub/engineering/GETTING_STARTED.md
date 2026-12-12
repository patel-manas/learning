# Week 1 — first vertical slice
Prerequisites: supported Go toolchain, Git, Docker optional, Node LTS for later UI. Verify versions locally.
1. Create backend module under incidenthub/backend; use module github.com/patel-manas/learning/incidenthub/backend.
2. Add cmd/api/main.go, internal/incidents, internal/platform/httpserver.
3. Implement GET /health/live, POST /api/v1/incidents and GET /api/v1/incidents/{id} with in-memory storage for synthetic data only. Protect map with mutex; use bounded request body, strict JSON, structured errors, server timeouts.
4. Add table-driven handler tests: valid, malformed, oversized, missing, concurrent reads/writes. Run go test ./... and go test -race ./... on supported platform.
5. Add request ID, status and duration logging; benchmark baseline. Simulate slow request and invalid payload; record observations.
6. Document ADR, commit tests and notes. No real user data until identity and tenant isolation are implemented.
Do not scaffold every future dependency now. Next week: bounded concurrent health checks and cancellation.