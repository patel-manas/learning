# Master plan: Production Backend Engineering with Go

## Goal
Develop senior-to-staff-level judgment in backend architecture, reliability, distributed systems and applied AI. This is a learning target, not a guarantee of promotion or job security.

## Cadence
52 weeks × 10 hours = 520 hours. Each quarter has 13 weeks. Learn language syntax just in time; prioritize correctness, patterns, failure modes, observability and measurable outcomes. Use AI to accelerate implementation, never as a substitute for verification.

## Capstone
Build an original multi-tenant incident management platform with Go, PostgreSQL, Redis, Kafka, OpenTelemetry, Prometheus, Grafana and local Kubernetes. Start as a modular monolith; split services only when justified. Add AI summaries and approval-gated workflows late. Use synthetic data, local infrastructure by default and explicit cost limits.

## Weekly curriculum

### Quarter 1

- [Week 1: Go service basics](curriculum/Q1-backend-foundations/week-01.md) — Reject invalid input with tested 4xx responses.
- [Week 2: Concurrency and cancellation](curriculum/Q1-backend-foundations/week-02.md) — Cancellation stops all workers.
- [Week 3: Go runtime and testing](curriculum/Q1-backend-foundations/week-03.md) — Race tests pass and before/after benchmark recorded.
- [Week 4: Service lifecycle](curriculum/Q1-backend-foundations/week-04.md) — Drain requests within configured deadline.
- [Week 5: Architecture boundaries](curriculum/Q1-backend-foundations/week-05.md) — Domain tests run without infrastructure.
- [Week 6: API contracts](curriculum/Q1-backend-foundations/week-06.md) — Contract tests catch incompatible changes.
- [Week 7: Business invariants](curriculum/Q1-backend-foundations/week-07.md) — Invalid transitions cannot persist.
- [Week 8: Idempotency](curriculum/Q1-backend-foundations/week-08.md) — Concurrent duplicate requests create one record.
- [Week 9: PostgreSQL foundations](curriculum/Q1-backend-foundations/week-09.md) — Migration tested on populated database.
- [Week 10: Transactions](curriculum/Q1-backend-foundations/week-10.md) — Invariant holds under concurrent tests.
- [Week 11: Query performance](curriculum/Q1-backend-foundations/week-11.md) — Compare query plans and measured improvement.
- [Week 12: Connection management](curriculum/Q1-backend-foundations/week-12.md) — Bounded waits and no leaked connections.
- [Week 13: Quarter review](curriculum/Q1-backend-foundations/week-13.md) — Publish ADR and incident report.

### Quarter 2

- [Week 14: Networking](curriculum/Q2-distributed-systems/week-14.md) — Explain latency breakdown with evidence.
- [Week 15: Caching](curriculum/Q2-distributed-systems/week-15.md) — Correct fallback and documented freshness bound.
- [Week 16: Cache at scale](curriculum/Q2-distributed-systems/week-16.md) — Bound origin requests during burst.
- [Week 17: Resilience](curriculum/Q2-distributed-systems/week-17.md) — Retry budget enforced.
- [Week 18: Admission control](curriculum/Q2-distributed-systems/week-18.md) — Healthy tenant retains defined service target.
- [Week 19: Messaging fundamentals](curriculum/Q2-distributed-systems/week-19.md) — Replay does not corrupt state.
- [Week 20: Transactional outbox](curriculum/Q2-distributed-systems/week-20.md) — No lost committed event in test.
- [Week 21: Consumer reliability](curriculum/Q2-distributed-systems/week-21.md) — Poison message isolated and replay documented.
- [Week 22: Workflow orchestration](curriculum/Q2-distributed-systems/week-22.md) — Workflow resumes without duplicate side effects.
- [Week 23: Distributed consistency](curriculum/Q2-distributed-systems/week-23.md) — Document consistency contract and verify behavior.
- [Week 24: Partitioning](curriculum/Q2-distributed-systems/week-24.md) — Compare two partition strategies.
- [Week 25: Coordination](curriculum/Q2-distributed-systems/week-25.md) — Stale worker cannot commit protected write.
- [Week 26: Quarter review](curriculum/Q2-distributed-systems/week-26.md) — Publish trade-off analysis and replay runbook.

### Quarter 3

- [Week 27: Observability foundations](curriculum/Q3-production-engineering/week-27.md) — Trace one request across components.
- [Week 28: Metrics and dashboards](curriculum/Q3-production-engineering/week-28.md) — Dashboard identifies bottleneck.
- [Week 29: Distributed tracing](curriculum/Q3-production-engineering/week-29.md) — Locate injected delay using trace.
- [Week 30: SLO engineering](curriculum/Q3-production-engineering/week-30.md) — Alert distinguishes sustained impact.
- [Week 31: Incident response](curriculum/Q3-production-engineering/week-31.md) — Write blameless postmortem with actions.
- [Week 32: Performance methodology](curriculum/Q3-production-engineering/week-32.md) — Reproducible baseline with environment details.
- [Week 33: CPU profiling](curriculum/Q3-production-engineering/week-33.md) — Measured improvement without correctness regression.
- [Week 34: Memory profiling](curriculum/Q3-production-engineering/week-34.md) — Stable heap after sustained load.
- [Week 35: Capacity planning](curriculum/Q3-production-engineering/week-35.md) — Document safe capacity and headroom.
- [Week 36: Load shedding](curriculum/Q3-production-engineering/week-36.md) — Critical traffic meets declared target.
- [Week 37: Database scaling](curriculum/Q3-production-engineering/week-37.md) — Explain measured trade-offs.
- [Week 38: Chaos engineering](curriculum/Q3-production-engineering/week-38.md) — Repeatable safe experiments with stop conditions.
- [Week 39: Quarter review](curriculum/Q3-production-engineering/week-39.md) — Publish dashboard, report and runbooks.

### Quarter 4

- [Week 40: Containers](curriculum/Q4-scale-and-ai/week-40.md) — Reproducible non-root image.
- [Week 41: Kubernetes fundamentals](curriculum/Q4-scale-and-ai/week-41.md) — Traffic only reaches ready pods.
- [Week 42: Scaling and rollout](curriculum/Q4-scale-and-ai/week-42.md) — Rollback demonstrated without data loss.
- [Week 43: Infrastructure as code](curriculum/Q4-scale-and-ai/week-43.md) — Reviewed plan; no paid deployment required.
- [Week 44: CI/CD and supply chain](curriculum/Q4-scale-and-ai/week-44.md) — Pipeline blocks failed quality gates.
- [Week 45: Security foundations](curriculum/Q4-scale-and-ai/week-45.md) — Negative authorization tests pass.
- [Week 46: API security](curriculum/Q4-scale-and-ai/week-46.md) — Threat model and regression tests.
- [Week 47: AI service integration](curriculum/Q4-scale-and-ai/week-47.md) — Validated output and deterministic fallback.
- [Week 48: Retrieval and evaluation](curriculum/Q4-scale-and-ai/week-48.md) — Tenant isolation and evaluation report.
- [Week 49: Agent workflows](curriculum/Q4-scale-and-ai/week-49.md) — No external side effect without approval.
- [Week 50: Disaster recovery](curriculum/Q4-scale-and-ai/week-50.md) — Verified restore with integrity checks.
- [Week 51: Production readiness](curriculum/Q4-scale-and-ai/week-51.md) — Document remaining risks and go/no-go decision.
- [Week 52: Portfolio and staff review](curriculum/Q4-scale-and-ai/week-52.md) — Explain decisions, failures and measured outcomes.

## Assessment
Quarterly reviews require working code, reproducible failure labs, architecture decisions, metrics, runbooks and a clear explanation of trade-offs. Track evidence rather than course completion.
