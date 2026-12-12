# Deployment and recovery
Local: Go API + React dev server + PostgreSQL via Compose. Add Redis/Kafka/Temporal/telemetry in later weeks using optional profiles. Keep services bound to localhost; use fake notification provider.
CI: format, vet, unit/race tests, integration tests, contract checks, dependency scan, SBOM, image build. Non-root runtime, minimal image, explicit limits.
Kubernetes: kind first; readiness checks dependencies required for serving, liveness checks process health, startup probe for slow boot; graceful termination and drain. Requests/limits based on measurement. HPA using CPU or queue metrics; canary and rollback; migrations backward-compatible.
Cloud optional: Terraform plan, VPC, managed DB, least privilege IAM, budgets, teardown. No credentials in Git.
Recovery: encrypted backups, restore drills, event replay; initial lab targets RPO <= 24h, RTO <= 2h, validate rather than promise. Document rollback, failover, verification and incident ownership.