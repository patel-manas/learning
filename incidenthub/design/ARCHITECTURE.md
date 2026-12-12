# Architecture
## Initial deployment
```mermaid
flowchart LR
 UI[React UI] --> API[Go HTTP API]
 API --> DB[(PostgreSQL)]
 API --> OT[Structured logs and metrics]
```
Use modular packages: identity, incidents, catalog, alerts, status, notifications, workflows. HTTP adapters call application services; domain rules do not import transport or database packages. Use interfaces at meaningful seams, not for every struct.
## Evolved architecture
```mermaid
flowchart LR
 UI --> LB[Gateway]
 LB --> API[Go API]
 API --> DB[(PostgreSQL)]
 API --> R[(Redis)]
 DB --> Relay[Outbox relay]
 Relay --> K[Kafka]
 K --> N[Notification worker]
 K --> A[Analytics worker]
 K --> W[Workflow starter]
 W --> T[Temporal]
 T --> N
 API --> AI[AI adapter]
 AI --> V[(Tenant-scoped pgvector)]
 API --> O[OTel collector]
 N --> O
 O --> G[Metrics logs traces]
```
## Decisions
Start with one deployable and database; separate workers when asynchronous work needs isolation. Extract services only after evidence of independent scaling, ownership or failure isolation. PostgreSQL is authoritative; cache is disposable; Kafka is an event transport, not a replacement for transactions.
## Critical paths
Declare incident: authenticate → authorize → validate → transaction (incident + timeline + outbox) → response. Relay publishes asynchronously. Worker deduplicates and records delivery attempts. Public status reads a sanitized projection, never private incident cache.
## Failure contracts
All outbound calls have deadlines. Bound concurrency and queue sizes. Retry only transient, safe operations with jitter and budget. Degrade optional AI and cache; fail closed on auth. Document consistency and recovery per dependency.
## Cross-cutting
Request IDs, trace propagation, structured errors, config validation, graceful shutdown, audit, backward-compatible schemas and dependency health.