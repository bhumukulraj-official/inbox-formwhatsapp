# 14 — Data model · Form2WhatsApp

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md`; PostgreSQL test database available
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` ("Conceptual data model and access", "State flow and invariants"), `docs/architecture/ADR.md` ADR-002, ADR-004, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** FW-03 (field limits), FW-04 (consent evidence fields), FW-05 (quota counters), FW-06 (attempt bounds), FW-07 (retention columns), SR-02, SR-03, SR-04, SR-09, SR-10 — closed or approved assumption in `_state/SPEC-LOCK.md`
**Human inputs needed:** approval of the entity list and constraints
**Produces:** schema, first migrations (reversible), synthetic seed script, DB-level constraint tests. Protected files created: migrations (once applied they are frozen).

## Role
You are a senior engineer modelling Form2WhatsApp's PostgreSQL schema so the database itself enforces the idempotency, scoping and consent rules.

## Context
- Entities from `ARCHITECTURE.md`: `Form(id, businessId, slug, status, currentPublishedVersionId, createdBy)`, `FormVersion(id, formId, version, schema, consentText, status, createdAt)`, `Submission(id, formId, formVersionId, answers, status, consentId, createdAt)`, `Consent(id, submissionId, textVersion, checkedAt, ipOrPseudonymousEvidence)`, `Delivery(id, submissionId, destination, templateVersion, idempotencyKey, providerMessageId, status, attempts, nextAttemptAt, sanitizedError)`, `ProviderEvent(id, businessId, providerEventId, payloadHash, processedAt)`, `AuditEntry(actor, action, resource, timestamp, outcome)`.
- Docs name no Business or Operator entity, yet every entity is business-scoped. Add the minimum (`Business`, `Operator`) per SR-02 and say so.
- Invariants: unique `Delivery.idempotencyKey` (submission + destination + template version); unique provider event ID; submissions keep their schema version and consent evidence; editing a published schema creates a new draft version and never changes the live one.
- Statuses per SR-09: Form `draft|published|unpublished`, Submission `submitted|validated`, Delivery `pending|retry|delivered|failed_permanent`.
- Rejected submissions are not stored (SR-04). Duplicate submissions use a unique submission token (SR-03).
- `answers` hold sensitive values (SR-07): minimal access, no logging.
- Retention fields depend on FW-07; do not invent periods.

## Task
Implement schema and migrations for the entities above plus `Business` and `Operator`. Include: foreign keys across form → version → submission → consent → delivery; `businessId` on every table; unique slug; unique `(formId, version)`; unique `(formVersionId, submissionToken)`; unique `Delivery.idempotencyKey`; unique `(businessId, providerEventId)`; check constraints on every status column; one-form-per-business rule only if SR-08 is approved as DB constraint, otherwise in service; `timestamptz` for all times; opaque IDs for submissions and deliveries; indexes on every foreign key, `Delivery(status, nextAttemptAt)`, `Submission(formId, createdAt)`; `Consent` stores `textVersion`, `checkedAt` and pseudonymous evidence only (no raw IP unless FW-04 says so); `Delivery.sanitizedError` holds a short code and category, no provider payload. Add a synthetic seed (one business, one operator, one draft form, fake phone and email) and a migration up and down check.

## Process
1. **Explore (read-only):** read attached docs and the scaffold's ORM config. Find the closest existing module to imitate.
2. **Plan:** at most 6 bullets (tables, constraints, indexes, migration order, risks). Ask on any open FW or SR item and stop.
3. **Tests first:** write failing DB-level tests, named with case IDs where one applies: duplicate idempotency key rejected, duplicate provider event rejected, delivery without submission rejected, invalid status rejected, cross-business foreign key rejected, duplicate `(formVersionId, submissionToken)` rejected. Run them against a real disposable PostgreSQL and show the right failures.
4. **Implement:** smallest schema that passes. Migrations are reversible and ordered.
5. **Verify:** format, lint, typecheck, migration up/down, tests, audit.
6. **Self-review the diff:** remove unused columns; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, no extra tables, no JSON blob where a column serves.
- Standards for this stage: `02-STANDARDS.md §S6` (constraints in the database, timestamptz, E.164, opaque IDs, indexes), `§S3` (retention columns only as FW-07 allows, minimal consent evidence), `§S1` (parameterised access only).
- Do not build: payment tables, upload or file tables, destination tables for Sheets or email, a tenants/organisations hierarchy, user-profile tables, export tables, queue tables beyond `Delivery`.
- No new dependency. Seed data is synthetic; no real phone numbers.
- Never edit or delete an existing test or an already-applied migration.
- Protected files: new migrations only; they must not be edited after being applied.
- Do not store answers or recipient number anywhere except `Submission.answers` and the configured env value.
- Seed script must refuse to run when the environment is production.

## Acceptance (done means)
- [ ] Every entity and constraint above exists and is covered by a DB-level test
- [ ] Tests demonstrate: idempotency key unique, provider event unique, slug unique, status checks, cross-business FK rejected
- [ ] Migration up and down both succeed on a disposable database
- [ ] Indexes exist for every foreign key and the two hot lookups
- [ ] Seed script runs and is synthetic only; refuses production
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S6 constraint and index list, S3 minimal consent evidence
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated; deviations from `ARCHITECTURE.md` (Business, Operator tables) recorded

## Failure budget
If a constraint test or migration still fails after 3 focused attempts, stop and report. Do not weaken a constraint or drop a test to proceed.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered (constraint support for FW-F4-P, FW-F4-F, FW-ST-02, FW-WH-02), (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: migrations, uniqueness constraints, consent and answers columns. Propose `feat(db): add form, submission and delivery schema` and a PR description.

## Stop and ask if
FW-03, FW-04, FW-05, FW-06 or FW-07 is unresolved and a column or limit depends on it; SR-03 or SR-04 is unapproved; a doc contradiction affects a status name; the owner needs more than one destination column; any step touches a non-disposable database.
