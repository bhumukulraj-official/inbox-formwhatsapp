# Architecture Decision Records — Form2WhatsApp

These records cover the ₹26,000 bounded pilot for one business, one hosted form and one named destination (WhatsApp proposed).

## ADR-001 — Next.js full-stack application with one destination adapter

- **Status:** Accepted
- **Context:** The original concept implied WhatsApp + Sheets + email. Three outside adapters plus a public form exceed the lower-band price. The core job is a consented form submission delivered to one place.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and exactly one destination adapter. The proposed adapter is WhatsApp; if it is not approved, the client selects one alternative and the studio re-quotes before build. Sheets and email adapters are later-phase work.
- **Consequences:** The pilot has one provider contract to secure and test. The client must close FW-01/FW-02 before build. Adding another destination requires a new ADR and written scope/price change.

## ADR-002 — PostgreSQL for forms, submissions, consent and delivery state

- **Status:** Accepted
- **Context:** Public submissions need validation, consent evidence, quota enforcement and idempotent delivery. Duplicate submissions/retries must not create duplicate provider messages.
- **Decision:** Use PostgreSQL for `Form`, `FormVersion`, `Submission`, `Consent`, `Delivery`, `ProviderEvent` and `AuditEntry`. Store the published schema version with each submission and enforce a unique delivery idempotency key (submission + destination + template version). Keep raw sensitive answers out of logs and use private/authorized access for submission reads.
- **Consequences:** Submission and delivery history is reproducible. The client must approve retention, quota and sensitive-field handling. Exact indexes and retention are set after FW-03 to FW-07 close.

## ADR-003 — Operator and public-respondent authorization

- **Status:** Accepted
- **Context:** The form is public, but submissions and delivery configuration are private. The worker must not change the form or destination.
- **Decision:** Use maintained operator authentication with secure sessions and business-scoped authorization. Expose only the published form and submission endpoint publicly, with no read/list permission. Require consent server-side. Worker validates/delivers but cannot edit form/destination or mark success without provider evidence. Rate-limit and apply spam/quota controls to public endpoints.
- **Consequences:** No public admin or submission dashboard is built. The client must own operator offboarding and destination credentials. A multi-client form platform or respondent accounts need a new ADR and price.

## ADR-004 — Queued, idempotent delivery to the single destination

- **Status:** Accepted
- **Context:** Provider calls can time out after acceptance, and public submissions can be retried. The pilot must not duplicate WhatsApp messages or claim delivery without evidence.
- **Decision:** Persist and validate the submission before acknowledging it, then create a PostgreSQL-backed delivery job for the single configured destination. Use bounded exponential backoff and an idempotency key of submission + destination + template version. Store provider ID/status and sanitized errors. Do not add Sheets/email adapters or an all-channel fan-out.
- **Consequences:** Provider outages leave visible queued/failed deliveries rather than false success. The operator reviews permanent failures. Higher volume, additional destinations or marketing campaigns require new scope, provider approval and capacity review.
