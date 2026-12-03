# Architecture — Form2WhatsApp

Status: proposed minimal design for the ₹26,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules and exactly one destination adapter.** Modules: operator identity/configuration → form builder/versioning → hosted public form/consent → validation/spam/quota → submission storage → single-destination delivery queue/status → audit/error handling. Every mutation passes server-side validation and business-scope authorization.

Data flow: draft schema → published version → public submission → consent/validation/spam/quota → persisted submission → idempotent delivery job → provider status. Delivery is queued with bounded retries; the form and submission path are synchronous. A provider failure leaves visible retryable state and never false success.

## Conceptual data model and access

- `Form(id,businessId,slug,status,currentPublishedVersionId,createdBy)` — Operator read/write; Public read published only.
- `FormVersion(id,formId,version,schema,consentText,status,createdAt)` — Operator read/write; Public read published schema/consent; Worker read.
- `Submission(id,formId,formVersionId,answers,status,consentId,createdAt)` — Operator read; Worker create/validate; Public create only, no read/list.
- `Consent(id,submissionId,textVersion,checkedAt,ipOrPseudonymousEvidence)` — Operator read; Worker create. Stores only approved evidence.
- `Delivery(id,submissionId,destination,templateVersion,idempotencyKey,providerMessageId,status,attempts,nextAttemptAt,sanitizedError)` — Operator read/retry; Worker create/update. Unique idempotency key.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID where callbacks exist.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact raw sensitive answers and tokens.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-form/submission/delivery relationships. Submissions retain their schema version and consent evidence. Exact indexes, quota counters and retention are implemented after FW-03 to FW-07 close.

## State flow and invariants

`draft → published → submitted → validated → delivered_or_retry`

- Valid publish: `draft → published`; editing creates a new draft version and leaves the live version unchanged until republished.
- Respondent submit: `published → submitted`; invalid/spam/quota rejection does not create a validated submission.
- Successful validation: `submitted → validated`; validation failure returns field errors.
- Provider acceptance: `validated → delivered_or_retry` with delivered status; transient failure remains retryable with bounded backoff; permanent failure requires operator review.
- Retrying the same submission + destination + template key cannot create a duplicate provider message.

Reject actions that do not apply to the current state and use version/transaction guards on competing mutations. A failed provider action preserves retryable state and visible evidence. No public submission can trigger an unapproved destination.

## Security and privacy model

- Single-business scope. Every form, submission, consent and delivery query checks business ownership; public routes expose only the published form and create-only submission endpoint.
- Use maintained operator auth with secure sessions. Worker validates/delivers but cannot edit form/destination. Public cannot read/list submissions or delivery status.
- Require consent server-side and retain only approved evidence. Validate field types/lengths, phone/email, select values and payload size; rate-limit public endpoints and apply spam/quota controls.
- Store provider secrets server-side and redact raw sensitive answers/tokens from logs and errors. Parameterize database access and sanitize rendered form content.
- Use synthetic submissions until the client approves production data, retention and backup. No Sheets/email provider receives data in the pilot.

## Product-specific safety / design decisions

- Exactly one destination is configured; WhatsApp is proposed and alternatives require re-quote.
- No delivery is marked successful without provider evidence; retries are idempotent.
- Raw sensitive answers are not logged.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
