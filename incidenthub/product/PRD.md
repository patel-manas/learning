# Product requirements — IncidentHub
## Problem
Responders lose time coordinating incidents across alerting, chat, ownership and status tools. Provide one authoritative incident lifecycle, timely escalation and auditable communication.
## Users
- Responder: acknowledge alerts, declare incidents, coordinate mitigation.
- Incident commander: assign roles, manage severity and communicate.
- Service owner: maintain catalog and on-call schedules.
- Organization admin: manage membership, integrations and policies.
- External subscriber: view public status only.
## MVP (Q1)
Create organizations, services and incidents; list/filter incidents; assign commander; change severity and state; record timeline; view dashboard. Local synthetic tenants only until real identity and isolation tests are in place.
## Requirements and acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| P1 | Incident lifecycle | Valid transitions only; concurrent changes cannot overwrite silently |
| P2 | Tenant isolation | Every tenant-owned read/write scoped to authenticated membership; negative tests |
| P3 | Timeline | State change and audit event commit atomically |
| P4 | Alert ingestion | Signed webhook, replay protection, deduplication and bounded payload |
| P5 | On-call | Resolve active responder across time zones and overrides |
| P6 | Escalation | Notify next responder if unacknowledged; stop on acknowledgement |
| P7 | Notifications | Retry transient failures, deduplicate and expose delivery status |
| P8 | Status pages | Explicitly published sanitized updates only; stale content policy |
| P9 | Postmortem | Draft, review and publish; track action items |
| P10 | Analytics | Define MTTA/MTTR precisely; report missing timestamps |
| P11 | AI | Evidence-linked summary; human approval for actions; tenant-scoped retrieval |
## Non-goals
Full commercial parity, billing, real paging guarantees, native mobile apps, autonomous remediation, multi-region active-active.
## Success
Demonstrate alert → incident → acknowledgement → mitigation → resolution → postmortem. Measure latency, duplicate effects, recovery, isolation and cost; publish evidence rather than claiming production readiness.
## UX
Dashboard, incident detail/timeline, catalog, on-call, workflows, status pages, analytics, settings. Keep React UI minimal; backend learning is the priority.