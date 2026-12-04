# 51 — Integration tests · Form2WhatsApp

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50-unit-test-gap-pass.md`; CI runs integration tests against a PostgreSQL service
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S1, §S6), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the integration tests written in `20`–`22` and `30`
**Gate:** FW-02 (provider payload shapes used by the HTTP fake)
**Human inputs needed:** none
**Produces:** new integration tests only (add-only), shared fixture builders for synthetic data. Protected files: none.

## Role
You are a senior engineer proving Form2WhatsApp's services, route handlers and database constraints work together against a real PostgreSQL.

## Context
- Boundaries to fake: the WhatsApp HTTP API (fake server with synthetic payloads shaped like the chosen provider's documented request, response, error and webhook formats), clock, randomness, ID generation. Nothing else.
- Flows: operator saves draft → publishes → respondent submits → delivery job → provider result → status, with failures and retries.
- DB rules to prove: unique idempotency key, unique provider event ID per business, status check constraints, cross-business foreign keys, slug uniqueness.
- Permission matrix from `15` (operator, respondent, anonymous, worker, other business) against each route.
- Cases covered here at integration level: FW-F1-P/F, FW-F2-P/F, FW-F3-P/F, FW-F4-P/F, FW-ST-04, FW-SEC-01, FW-WH-01 to FW-WH-03, FW-AU-01.
- Webhook signature is checked over the raw body; replays by event ID.

## Task
1. Identify integration-level gaps against the case table in `_state/PROGRESS.md`.
2. Add tests that call route handlers end to end with a real session for the operator and no session for the public, using a disposable database that is reset between tests (schema per run).
3. Add contract tests for the adapter against the fake server: success, denied template, invalid recipient, rate limit, timeout, malformed response, and the webhook cases (valid, forged, replayed, unknown message ID).
4. Add DB constraint tests for every invariant listed in Context, executed through the service layer and directly.
5. Add the audit assertions: entries exist for publish, unpublish, edit, manual retry, destination change; none contains answers or tokens.

## Process
1. **Explore (read-only):** read existing integration tests and fixtures; run them; note gaps.
2. **Plan:** at most 6 bullets (gaps, tests, fixtures).
3. **Tests first:** tests-only stage; write them, run them and show the output. Any failure that points to a product bug is reported, not patched.
4. **Implement:** no production code changes.
5. **Verify:** format, lint, typecheck, full integration suite twice (order independence), audit.
6. **Self-review the diff:** only tests and fixture builders.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small fixture builders, behaviour names with case IDs, one idea per test.
- Standards for this stage: `02-STANDARDS.md §S7` (real database, fakes only at boundaries, deterministic, order independent), `§S1` (webhook raw body, access control), `§S6` (constraints, 409 and 429 statuses).
- **Anti-cheating:** no hard-coded expected values lifted from implementation output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test (do not mock the services, the DB or the state machine), no swallowed exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour. Readable failure messages.
- Do not build: new features, UI tests, tests against the live provider, load tests.
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit or delete an existing test. Never point tests at a non-disposable database.
- Do not change production code or protected files.
- Payloads use synthetic phone numbers, fake tokens and fake provider IDs.

## Acceptance (done means)
- [ ] Every case listed in Context has an integration test named with its ID, or an explicit "proven at unit level" note
- [ ] Contract tests cover each provider outcome and each webhook case
- [ ] DB constraint tests prove idempotency key, provider event, status and cross-business rules
- [ ] Tests pass twice in a row and in randomised order
- [ ] No sleep-based waits
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S7 real DB, S1 webhook and access tests
- [ ] Diff contains only new tests and fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same test fails after 3 focused attempts, stop. Report what you tried, what you observed and your hypothesis. Do not edit the test to match a bug.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions about provider payload shapes, (6) open questions and suspected bugs, (7) human review focus: webhook and permission tests, fixture builders. Propose `test: add integration and contract tests` and a PR description.

## Stop and ask if
Provider payload shapes are unknown (FW-02); tests need a live provider or credentials; a test would require editing production code; the database cannot be isolated per run.
