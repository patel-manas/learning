# Observability and SRE
Instrument from week 1; expand in Q3. Structured logs: timestamp, level, service, request_id, trace_id, error_code; no secrets or raw payloads. Trace HTTP, SQL, Kafka producer/consumer and workflow activities; propagate context and use links for asynchronous work.
| Signal | Metrics |
|---|---|
| API | request count, duration histogram, in-flight, errors by route template |
| DB | query duration, pool wait, active connections, locks |
| Go | goroutines, heap, GC, CPU |
| Kafka | consumer lag, processing rate, DLQ count |
| Outbox | unpublished count, oldest age |
| Notifications | delivery latency, retry count, failure rate |
| AI | latency, token usage, evaluation failures |
Avoid user/incident IDs as metric labels.
## Proposed lab SLOs
99.9% successful eligible API requests over 30 days; 95% eligible reads under 250ms; 99% accepted synthetic alerts processed within 60s. Define denominator, exclude client errors but include overload 503; measure before claiming. 99.9% time-based equivalent is 43.2 minutes/30 days; request-based budgets use failed requests instead.
## Alerts
Multi-window burn-rate alerts for availability; oldest outbox age and lag tied to processing SLO; page on user impact, ticket slow trends. Dashboards RED and USE. Runbook: confirm impact, inspect recent changes, correlate traces, mitigate, verify, postmortem.