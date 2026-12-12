# Logical ERD
Tenant-owned tables include org_id. Use UUID identifiers, timestamptz UTC, explicit foreign keys and composite tenant-scoped references. The diagram is logical; migrations will be implemented incrementally.
```mermaid
erDiagram
 ORGANIZATION ||--o{ MEMBERSHIP : contains
 USER ||--o{ MEMBERSHIP : joins
 ORGANIZATION ||--o{ SERVICE : owns
 ORGANIZATION ||--o{ INCIDENT : owns
 SERVICE ||--o{ ALERT : receives
 INCIDENT o|--o{ ALERT : groups
 INCIDENT ||--o{ INCIDENT_SERVICE : affects
 SERVICE ||--o{ INCIDENT_SERVICE : linked
 INCIDENT ||--o{ TIMELINE_EVENT : records
 INCIDENT ||--o{ INCIDENT_ROLE : assigns
 MEMBERSHIP ||--o{ INCIDENT_ROLE : fills
 ORGANIZATION ||--o{ SCHEDULE : owns
 SCHEDULE ||--o{ SHIFT : contains
 MEMBERSHIP ||--o{ SHIFT : covers
 ORGANIZATION ||--o{ ESCALATION_POLICY : owns
 ESCALATION_POLICY ||--o{ ESCALATION_STEP : contains
 SCHEDULE ||--o{ ESCALATION_STEP : targets
 INCIDENT ||--o{ WORKFLOW_RUN : triggers
 WORKFLOW_RUN ||--o{ NOTIFICATION : sends
 ORGANIZATION ||--o{ STATUS_PAGE : owns
 STATUS_PAGE ||--o{ STATUS_UPDATE : publishes
 INCIDENT ||--o{ STATUS_UPDATE : references
 INCIDENT ||--o| POSTMORTEM : documents
 POSTMORTEM ||--o{ ACTION_ITEM : tracks
 ORGANIZATION ||--o{ OUTBOX_EVENT : emits
 ORGANIZATION ||--o{ INTEGRATION : configures
 ORGANIZATION ||--o{ IDEMPOTENCY_KEY : scopes
```
## Data dictionary
| Table | Key fields beyond id/org_id | Constraints/indexes |
|---|---|---|
| organization | slug, name | unique slug |
| user | issuer, subject, display_name | unique issuer/subject |
| membership | user_id, role | unique org/user |
| service | name, owner_membership_id | unique org/name |
| incident | title, severity, state, version, declared_at, acknowledged_at, resolved_at | index org/state/declared_at/id |
| incident_service | incident_id, service_id | unique org/incident/service |
| alert | integration_id, external_id, service_id, incident_id nullable, received_at, payload | unique org/integration/external_id |
| timeline_event | incident_id, actor_id, sequence, kind, payload, occurred_at | unique org/incident/sequence |
| incident_role | incident_id, membership_id, role | unique org/incident/role/membership |
| schedule | name, timezone | IANA timezone |
| shift | schedule_id, membership_id, starts_at, ends_at, priority | end > start; index org/schedule/start |
| escalation_policy | name, version | unique org/name/version |
| escalation_step | policy_id, position, schedule_id, delay_seconds | unique org/policy/position |
| workflow_run | incident_id, policy_version, state, next_due_at | index state/next_due_at |
| notification | workflow_run_id, recipient, channel, dedupe_key, state, attempts | unique org/dedupe_key |
| status_page | slug, visibility | unique slug |
| status_update | page_id, incident_id, sanitized_body, published_at | index page/published_at |
| postmortem | incident_id, body, state | unique org/incident |
| action_item | postmortem_id, owner_id, due_at, state | index org/state |
| outbox_event | aggregate_id, type, schema_version, payload, created_at, published_at | partial index unpublished |
| integration | provider, secret_ref, enabled | never store plaintext credentials |
| idempotency_key | actor_id, operation, key, request_hash, response, expires_at | unique org/actor/operation/key |
## Invariants
Composite foreign keys (org_id, referenced_id) prevent cross-tenant links. Incident version supports optimistic concurrency; timeline sequence allocated in same transaction. Outbox and incident mutations atomic. Consumer inbox unique (consumer,event_id) for transactional dedupe. Public status read model contains only approved fields. Retention, deletion and archival require explicit policy.
## Migration strategy
Expand → backfill in bounded batches → validate → switch readers → contract in later release. Test rollback/forward recovery and locks against populated fixtures.