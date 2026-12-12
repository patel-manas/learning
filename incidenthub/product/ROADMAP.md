# Feature roadmap

Each week delivers a vertical slice, tests, failure evidence and an ADR or runbook where relevant. Early tenant identity is synthetic; real access control is mandatory before external exposure. Minimal telemetry starts immediately.

| Week | Product increment | Engineering curriculum |
|---|---|---|
| 1 | Health APIs | [Go service basics](../../curriculum/Q1-backend-foundations/week-01.md) |
| 2 | Concurrent health checker | [Concurrency and cancellation](../../curriculum/Q1-backend-foundations/week-02.md) |
| 3 | Middleware and tests | [Go runtime and testing](../../curriculum/Q1-backend-foundations/week-03.md) |
| 4 | Graceful shutdown | [Service lifecycle](../../curriculum/Q1-backend-foundations/week-04.md) |
| 5 | Incident domain | [Architecture boundaries](../../curriculum/Q1-backend-foundations/week-05.md) |
| 6 | Incident listing | [API contracts](../../curriculum/Q1-backend-foundations/week-06.md) |
| 7 | Lifecycle state machine | [Business invariants](../../curriculum/Q1-backend-foundations/week-07.md) |
| 8 | Retry-safe creation | [Idempotency](../../curriculum/Q1-backend-foundations/week-08.md) |
| 9 | Organizations and schemas | [PostgreSQL foundations](../../curriculum/Q1-backend-foundations/week-09.md) |
| 10 | Concurrent updates | [Transactions](../../curriculum/Q1-backend-foundations/week-10.md) |
| 11 | Service catalog | [Query performance](../../curriculum/Q1-backend-foundations/week-11.md) |
| 12 | Timeline | [Connection management](../../curriculum/Q1-backend-foundations/week-12.md) |
| 13 | MVP release | [Quarter review](../../curriculum/Q1-backend-foundations/week-13.md) |
| 14 | Alert integrations | [Networking](../../curriculum/Q2-distributed-systems/week-14.md) |
| 15 | Public status pages | [Caching](../../curriculum/Q2-distributed-systems/week-15.md) |
| 16 | Hot status pages | [Cache at scale](../../curriculum/Q2-distributed-systems/week-16.md) |
| 17 | Webhook delivery | [Resilience](../../curriculum/Q2-distributed-systems/week-17.md) |
| 18 | Tenant limits | [Admission control](../../curriculum/Q2-distributed-systems/week-18.md) |
| 19 | Event streaming | [Messaging fundamentals](../../curriculum/Q2-distributed-systems/week-19.md) |
| 20 | Outbox | [Transactional outbox](../../curriculum/Q2-distributed-systems/week-20.md) |
| 21 | Notification workers | [Consumer reliability](../../curriculum/Q2-distributed-systems/week-21.md) |
| 22 | Escalation | [Workflow orchestration](../../curriculum/Q2-distributed-systems/week-22.md) |
| 23 | On-call schedules | [Distributed consistency](../../curriculum/Q2-distributed-systems/week-23.md) |
| 24 | Alert routing | [Partitioning](../../curriculum/Q2-distributed-systems/week-24.md) |
| 25 | Scheduled jobs | [Coordination](../../curriculum/Q2-distributed-systems/week-25.md) |
| 26 | Distributed release | [Quarter review](../../curriculum/Q2-distributed-systems/week-26.md) |
| 27 | Telemetry | [Observability foundations](../../curriculum/Q3-production-engineering/week-27.md) |
| 28 | Dashboards | [Metrics and dashboards](../../curriculum/Q3-production-engineering/week-28.md) |
| 29 | Tracing | [Distributed tracing](../../curriculum/Q3-production-engineering/week-29.md) |
| 30 | SLO monitoring | [SLO engineering](../../curriculum/Q3-production-engineering/week-30.md) |
| 31 | Incident drill | [Incident response](../../curriculum/Q3-production-engineering/week-31.md) |
| 32 | Traffic generator | [Performance methodology](../../curriculum/Q3-production-engineering/week-32.md) |
| 33 | Alert throughput | [CPU profiling](../../curriculum/Q3-production-engineering/week-33.md) |
| 34 | Worker memory | [Memory profiling](../../curriculum/Q3-production-engineering/week-34.md) |
| 35 | Capacity | [Capacity planning](../../curriculum/Q3-production-engineering/week-35.md) |
| 36 | Priority processing | [Load shedding](../../curriculum/Q3-production-engineering/week-36.md) |
| 37 | History storage | [Database scaling](../../curriculum/Q3-production-engineering/week-37.md) |
| 38 | Chaos tests | [Chaos engineering](../../curriculum/Q3-production-engineering/week-38.md) |
| 39 | Game day | [Quarter review](../../curriculum/Q3-production-engineering/week-39.md) |
| 40 | Containers | [Containers](../../curriculum/Q4-scale-and-ai/week-40.md) |
| 41 | Kubernetes | [Kubernetes fundamentals](../../curriculum/Q4-scale-and-ai/week-41.md) |
| 42 | Scaling and rollout | [Scaling and rollout](../../curriculum/Q4-scale-and-ai/week-42.md) |
| 43 | Cloud IaC | [Infrastructure as code](../../curriculum/Q4-scale-and-ai/week-43.md) |
| 44 | CI/CD | [CI/CD and supply chain](../../curriculum/Q4-scale-and-ai/week-44.md) |
| 45 | Enterprise identity | [Security foundations](../../curriculum/Q4-scale-and-ai/week-45.md) |
| 46 | Secure integrations | [API security](../../curriculum/Q4-scale-and-ai/week-46.md) |
| 47 | AI summaries | [AI service integration](../../curriculum/Q4-scale-and-ai/week-47.md) |
| 48 | Similar incidents | [Retrieval and evaluation](../../curriculum/Q4-scale-and-ai/week-48.md) |
| 49 | AI remediation proposals | [Agent workflows](../../curriculum/Q4-scale-and-ai/week-49.md) |
| 50 | Recovery | [Disaster recovery](../../curriculum/Q4-scale-and-ai/week-50.md) |
| 51 | Readiness | [Production readiness](../../curriculum/Q4-scale-and-ai/week-51.md) |
| 52 | Final release | [Portfolio and staff review](../../curriculum/Q4-scale-and-ai/week-52.md) |

Quarter gates: Q1 working local MVP; Q2 asynchronous workflows; Q3 measured reliability; Q4 deployable secured AI-enabled platform. Scope can be reduced to preserve depth.