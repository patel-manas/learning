# Events, lifecycle and workflows
## Incident lifecycle
```mermaid
stateDiagram-v2
 [*] --> declared
 declared --> investigating
 investigating --> mitigating
 mitigating --> monitoring
 monitoring --> mitigating
 monitoring --> resolved
 resolved --> investigating: reopen
```
Acknowledgement is separate from state. Reopening records a new lifecycle event; analytics define which resolution is counted. All transitions require authorization, expected version and audit.
## Event envelope
event_id, org_id, aggregate_id, aggregate_version, event_type, schema_version, occurred_at, traceparent, payload. Examples incident.declared.v1, incident.state_changed.v1, alert.received.v1, notification.requested.v1, notification.delivered.v1.
Partition by org + incident id for per-incident ordering; no global ordering assumption. Consumers handle duplicates and gaps. Schema changes additive first.
## Outbox
Write domain mutation and event in one transaction. Relay claims bounded batches, publishes, marks success; crash after publish causes duplicate. Consumer inbox and business effect share transaction where possible. External delivery uses provider idempotency keys where supported; otherwise document ambiguity and reconcile.
## Escalation
Snapshot policy version at run start. Resolve schedule at each step, create delivery request, wait until acknowledgement or deadline, advance. Durable timers and retries; Temporal activities idempotent. Cancel on resolution or acknowledgement. Use fake provider in labs.
## DLQ
Classify permanent vs transient errors; bounded retries; quarantine malformed events with redacted metadata; replay after fix with audit and dedupe.