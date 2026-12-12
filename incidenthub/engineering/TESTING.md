# Testing and failure labs
Unit domain invariants; integration real PostgreSQL/Redis/Kafka via containers; contract OpenAPI and event schema; end-to-end alert-to-resolution; race detector and fuzz parsers; load and soak; security negative tests.
| Lab | Inject | Verify |
|---|---|---|
| F01 | DB pool exhaustion | Bounded wait, no leaks, recovery |
| F02 | Kafka consumer pause | Lag alert, drain without duplicate effects |
| F03 | Hot cache expiry | Origin concurrency bounded |
| F04 | Worker goroutine leak | Profile identifies cause; stable after fix |
| F05 | Provider 503 | Retry budget and circuit breaker |
| F06 | Cross-tenant ID | Denied without data leakage |
| F07 | Bad deployment | Alert and rollback |
| F08 | Malicious AI context | No unauthorized tool execution |
| F09 | Relay crash after publish | No lost committed event, dedupe |
| F10 | Backup restore | Integrity and measured RPO/RTO |
For each lab: hypothesis, baseline, bounded local fault, stop condition, telemetry, mitigation, retest, postmortem. Never inject into employer or public systems.