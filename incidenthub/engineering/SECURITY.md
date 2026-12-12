# Security and privacy
Threat model: untrusted browser, webhook senders, tenants, external providers and LLM inputs. Assets: incident content, credentials, contact details, audit records.
- OIDC verify issuer, audience, signature, expiry; secure sessions, CSRF protection for cookie auth.
- RBAC roles admin, responder, viewer; object-level tenant authorization on every access. Composite FK and optional PostgreSQL RLS defense in depth; test pool context reset.
- Webhooks verify raw-body HMAC constant-time, timestamp window, replay key; limit body and rate.
- Outbound integrations prevent SSRF: allowlist destinations, validate redirects and resolved IPs, restrict egress.
- Parameterized SQL, output escaping, CSP, CORS allowlist, secret manager; no secrets in logs or repo.
- Public status separate sanitized projection; cache key includes visibility and tenant as appropriate.
- AI retrieval tenant-filtered before ranking; untrusted retrieved text cannot grant permissions; tool calls validated and approval-gated; redact sensitive data.
- Audit privileged actions; retention and deletion policy; dependency scans and least privilege.
Acceptance: cross-tenant negative tests, expired token, replay, malicious URL, injection, unauthorized tool call. Local synthetic data only.