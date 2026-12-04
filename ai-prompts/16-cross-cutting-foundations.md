# 16 — Cross-cutting foundations · Form2WhatsApp

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold.md`, `14-data-model.md`, `15-auth-permissions.md`. **This runs before any `20+` feature prompt.**
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md` (Environment separation, Monitoring), `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S5, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** FW-05 (rate limit and quota numbers), FW-07 and SR-07 (what must be redacted)
**Human inputs needed:** none beyond approved FW-05 numbers
**Produces:** shared modules used by every feature. Protected files: none.

## Role
You are a senior engineer building the shared foundations of Form2WhatsApp once, so features do not reinvent them.

## Context
- Never log: answer values, consent evidence, destination recipient, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_WEBHOOK_SECRET`, `SESSION_SECRET`, passwords (`02-STANDARDS.md §S1` Logging, SR-07).
- Errors use one envelope `{ code, message, details? }` with 400/422, 401, 403, 404, 409 stale write, 429 limit or quota (`§S6`).
- Public submit needs rate limit, size cap and quota; storage for counters is PostgreSQL, no Redis (`ADR-002`).
- Idempotency key is `submission + destination + template version` (ADR-004, ADR-002); submissions use a client token (SR-03).
- Competing mutations use a version or transaction guard (`ARCHITECTURE.md` "State flow and invariants").
- Audit: `AuditEntry(actor, action, resource, timestamp, outcome)` redacts answers and tokens.
- Case IDs: FW-SEC-02, FW-SEC-03, FW-AU-01 (helper part).

## Task
Build, with unit tests: structured JSON logger to stdout with level, timestamp, request ID and a redaction layer (key-name based and value-shape based for phone, email, bearer tokens); request ID middleware; error envelope helper and mapping from domain errors to status codes; liveness and readiness endpoints (readiness checks the database); security headers (HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame restrictions) with a test that asserts each header; input-validation helper around the schema library with size caps; rate-limiter and quota counter backed by PostgreSQL, with an injectable clock; idempotency-key builder (pure function); optimistic version-guard helper that yields 409; audit-entry writer; clock and ID-generator interfaces so tests are deterministic; graceful-shutdown helper for the worker.

## Process
1. **Explore (read-only):** read attached docs and scaffold. Find the closest existing module style.
2. **Plan:** at most 6 bullets. Ask if FW-05 numbers or redaction rules are unclear, then stop.
3. **Tests first:** write failing tests: a log line containing an email, a phone and a bearer token is redacted; an error thrown with an answers object never exposes values; headers present; rate limiter returns 429 after N calls and resets by the injected clock; idempotency key is stable and different per template version; version guard throws 409 on a stale write; readiness fails when the database is unreachable. Show failures.
4. **Implement:** pure functions where possible; thin framework glue.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove options nobody asked for; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure helpers, injected clock and IDs, no logger abstraction layers, no `utils` dumping ground (name modules by purpose).
- Standards for this stage: `02-STANDARDS.md §S1` (logging V16, headers, abuse limits), `§S5` (JSON logs, health, graceful shutdown), `§S6` (error envelope, idempotency, version guard).
- Do not build: a metrics or APM stack, an external rate-limit service, Redis, feature-specific code, CAPTCHA integration (FW-05 decides the mechanism), email or Sheets clients.
- No new dependency except one named in `_state/PLAN.md` (logger, validation library).
- Never weaken tests. Never log request bodies as a default.
- Do not put form answers into any log field, even at debug level.
- CSP must not use `unsafe-inline` for scripts unless the plan records why.
- Redaction tests use synthetic values only.

## Acceptance (done means)
- [ ] Logger redaction tests pass for email, phone, bearer token and any key named in SR-07
- [ ] Error envelope maps 400/422, 401, 403, 404, 409, 429 as specified
- [ ] Headers test asserts each header from `02-STANDARDS.md §S1`
- [ ] Rate limit and quota tests run on an injected clock without sleeps
- [ ] Idempotency key and version guard tests pass; stale write yields 409
- [ ] Liveness and readiness endpoints tested
- [ ] Standards checks: S1 logging, S5 health, S6 envelope
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only shared modules; no feature code
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check fails after 3 focused attempts, stop. Report what you tried, what you observed and your hypothesis. Do not weaken redaction rules or delete a test.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered (support for FW-SEC-02, FW-SEC-03, FW-AU-01), (4) new dependencies (should be none), (5) assumptions, (6) open questions, (7) human review focus: redaction rules, CSP, rate limiter, idempotency builder. Propose `feat: add logging, errors, limits and health foundations` and a PR description.

## Stop and ask if
FW-05 numbers are missing and the limiter needs defaults; SR-07 redaction scope is unapproved; a library would add a hosted service; hosting rules out standard stdout logging.
