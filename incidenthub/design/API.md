# API contract draft
Base /api/v1. JSON; UTC RFC3339 timestamps; UUID identifiers. Authenticated tenant routes /orgs/{orgId}/... verify membership on server. Never trust a client tenant header.
| Method | Path relative to org | Purpose |
|---|---|---|
| POST | /incidents | Declare incident; Idempotency-Key |
| GET | /incidents | Filter by state/severity/service; cursor pagination |
| GET | /incidents/{id} | Read incident |
| PATCH | /incidents/{id} | Update metadata; If-Match version |
| POST | /incidents/{id}/transitions | Transition state; version + idempotency |
| GET | /incidents/{id}/timeline | Ordered cursor |
| POST | /services | Register service |
| GET | /services | List catalog |
| POST | /schedules | Create schedule |
| GET | /schedules/{id}/on-call | Resolve at timestamp |
| POST | /incidents/{id}/acknowledgements | Stop escalation |
| POST | /incidents/{id}/postmortem | Draft postmortem |
| POST | /incidents/{id}/ai-summary | Async summary job |
| GET | /jobs/{id} | Job status |
Separate endpoints: POST /webhooks/{integrationId} (signature + timestamp + replay checks); GET /public/status/{slug} (sanitized); GET /health/live and /health/ready.
## Examples
POST incidents body: {"title":"Synthetic payment latency","severity":"SEV2","serviceIds":["uuid"]}. Return 201, Location, incident id/state/version. Same key and same body returns original response; changed body returns 409.
Transition body: {"to":"mitigating","reason":"Rollback underway","expectedVersion":3}. Return updated version; conflict 409 for stale version or 412 when using If-Match.
## Errors
application/problem+json: type, title, status, detail, instance, code, requestId. 400 invalid JSON, 401 unauthenticated, 403 forbidden, 404 absent or concealed resource, 409 conflict, 422 invalid transition, 429 limit, 503 unavailable. Do not leak internal errors.
## Pagination
Opaque cursor over stable (created_at,id), max page size 100; bind cursor to filter and tenant. OpenAPI specification and contract tests to be added before implementing endpoints.