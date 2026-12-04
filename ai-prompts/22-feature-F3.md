# 22 — Feature F3: store validated submissions · Form2WhatsApp

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2.md`; published form, consent notice and public route exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 "F3 — Store validated submissions" and "State and action rules", `docs/engineering/TESTING_STRATEGY.md` (FW-F3-P / FW-F3-F, FW-ST-04, FW-SEC-02, FW-SEC-03), `docs/architecture/ARCHITECTURE.md`, `ADR.md` ADR-003/ADR-004, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3, §S4, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 and F2 files listed in `_state/PLAN.md`
**Gate:** FW-03, FW-04, FW-05 (spam mechanism, quota, rate limits, rejection behaviour), FW-07 (sensitive fields, retention), SR-03 (duplicate token), SR-04 (rejections not stored), SR-06 (minors), SR-07
**Human inputs needed:** approved FW-05 numbers and spam mechanism; approved FW-04 evidence fields
**Produces:** public submit endpoint, submission service, consent record writer, quota counter use, operator submission list and detail, tests. Protected files: none.

## Role
You are a senior engineer on Form2WhatsApp building the public submission path, imitating the F1 and F2 anchors.

## Context
- Actors: public respondent submits; the service validates and stores; operator reads.
- Input: published schema version, answers, consent flag, timestamp, spam and quota signals. Output: a `Submission` in `validated` state with consent evidence and an opaque submission ID, or an explicit rejection (invalid, spam, quota).
- Validation: server-side per field, consent required, payload and field limits, spam protection and business/form quota. Raw answers are excluded from logs (SR-07).
- Empty state: no submissions shows an empty operator list and the published form link.
- Error state: invalid input returns field errors without losing safe values; quota or spam rejection is explicit and creates no deliverable submission (SR-04).
- Permission failure: respondent cannot read or list submissions; cross-form and cross-business denied.
- Submit path is synchronous: validate, persist submission and `Consent` in one transaction, create the `Delivery` job row, then acknowledge (ADR-004). The delivery itself is `23`, `30`, `35`.
- Submission stores `formVersionId` of the live version at submit time (`FW-ST-04`).
- Duplicate submission token returns the original result and creates nothing (SR-03).

## Task
Implement F3:
1. Pure `validateAnswers(publishedSchema, answers)` (types, required, lengths, select values in the option list, E.164 phone, email), with error shape matching F1.
2. `submitForm` service: size cap, rate limit and quota from `16` (FW-05), honeypot or approved spam mechanism, consent flag must be exactly true, token dedupe, one transaction writing `Submission(status=validated)`, `Consent(textVersion, checkedAt, pseudonymous evidence)` and the pending `Delivery` row with the idempotency key from `16`. Return a short receipt (submission ID only).
3. Public `POST` route (create only, no GET list), wired into the F2 hosted page: field errors preserved, safe values re-shown, spam and quota errors generic and explicit.
4. Operator list (paginated, hard limit) and detail views scoped by `businessId`. Answer values are shown only on the detail view to the operator.
5. Rejections write an `AuditEntry` with reason and no answers (SR-04).

## Process
1. **Explore (read-only):** read attached docs and anchors. Imitate their layout, errors and test style.
2. **Plan:** at most 6 bullets. Stop and ask if FW-05, FW-04 evidence fields or SR-03/SR-04/SR-06 are unapproved.
3. **Tests first:** `FW-F3-P stores a consented valid submission once with schema version and consent evidence`; `FW-F3-P operator reads the stored submission`; `FW-F3-F rejects missing consent and stores nothing`; `FW-F3-F rejects invalid fields with field errors and creates nothing deliverable`; `FW-F3-F rejects spam and quota breaches explicitly`; `FW-F3-F denies respondent listing and cross-business reads`; `FW-SEC-02 logs contain no answer values on success and on rejection`; `FW-SEC-03 rejects over-long text, malformed phone and email, and script content stored as text`; duplicate token creates one submission. Show failures.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit, axe on form and operator list.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure validator, one transaction in the service, thin route, no framework logic in domain code.
- Standards for this stage: `02-STANDARDS.md §S1` (allow-list validation, rate and size limits, no answers in logs, create-only public endpoint, CSRF-free but origin-checked public route), `§S3` (consent enforced server-side, evidence minimal, minors gate SR-06), `§S4` (field errors as text tied to inputs, `type="tel"`/`"email"`), `§S6` (409 duplicate, 429 limit or quota, E.164, UTC timestamps).
- Do not build: file upload, conditional logic, unlimited submissions, public receipt page showing answers, respondent edit or delete, CAPTCHA vendor unless FW-05 and the plan approve it, webhook callbacks to third parties.
- No new dependency unless `_state/PLAN.md` names it.
- Never weaken or delete existing tests.
- Never store raw IP unless FW-04 says so; store the approved pseudonymous evidence only.
- Never log answers, recipient number or tokens.
- Do not change protected files.

## Acceptance (done means)
- [ ] FW-F3-P: stored once, with schema version, consent evidence and a pending delivery row; operator can read it
- [ ] FW-F3-F: missing consent, invalid fields, spam, quota create nothing deliverable and show safe errors
- [ ] FW-SEC-02, FW-SEC-03 covered at unit and integration level
- [ ] FW-ST-04: submission keeps its schema version after the form is edited
- [ ] Respondent list and cross-business read denied
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S1 denial tests, S1 log-redaction test, S3 consent test, S4 axe run
- [ ] Diff contains only F3 work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs now covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: transaction boundary, consent enforcement, rate limit and quota, log redaction test. Propose `feat(submission): store validated submissions with consent` and a PR description.

## Stop and ask if
FW-05 numbers or spam mechanism are missing; SR-06 says minors may respond; the owner wants rejected answers stored; a vendor spam service is suggested (processor decision); real respondent data is requested for testing.
