# 54 — Concurrency, idempotency and resilience · Form2WhatsApp

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `35-background-work.md`, `51-integration-tests.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (State, provider and idempotency checks), `docs/architecture/ARCHITECTURE.md` (State flow and invariants), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md` (Idempotency, Failure, Retry), `docs/architecture/ADR.md` ADR-004, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the `35` worker tests
**Gate:** FW-06 (retry and idempotency rules), SR-03 (duplicate submission token), SR-11 (ambiguous timeout handling)
**Human inputs needed:** none
**Produces:** new integration tests with deterministic clock, random source and ID source. Protected files: none.

## Role
You are a senior engineer proving that Form2WhatsApp never sends a duplicate WhatsApp message and recovers from races and provider faults.

## Context
- Docs rules to prove: the same payload submitted twice follows the approved duplicate behaviour (SR-03: same submission token creates one submission); retrying the same delivery job creates no second message; provider timeout after acceptance then retry with the same key gives one logical delivery; schema edits after publish leave the live form unchanged and submissions keep their version.
- Idempotency key: submission + destination + template version. Unique `Delivery.idempotencyKey` and unique `(businessId, providerEventId)` are database constraints.
- Version guards on competing mutations return 409 (`ARCHITECTURE.md`).
- Worker claims due deliveries with row locking; shutdown releases the row.
- A webhook can arrive before, after or twice around the send result.
- Cases: FW-ST-02, FW-ST-03, FW-WH-02, FW-F4-F (duplicate part).

## Task
Write deterministic tests for:
1. Double submit: two concurrent POSTs with the same token produce one submission, one consent, one delivery.
2. Same payload with different tokens: behaviour as approved in `_state/SPEC-LOCK.md`, asserted explicitly (two submissions, one delivery each, no cross-merge).
3. Two workers racing for one due delivery: one send in the fake.
4. Timeout after provider acceptance: the fake accepts and drops the response; the worker records `unknown`; a later retry with the same key results in one provider message; the status webhook then resolves it to `delivered`.
5. Webhook before send result, webhook twice, webhook after manual retry: one logical delivery, status correct.
6. Manual retry concurrent with the worker: one wins (409 or no-op), one message.
7. Stale version on concurrent form edit and publish: 409, no lost update, live version unchanged.
8. Provider down for the whole backoff window: row ends `failed_permanent` after the cap, then a manual retry succeeds once the fake recovers, no duplicate.
9. Clock skew or restart mid-attempt: attempt row survives, no resend before the reconciliation window.

## Process
1. **Explore (read-only):** read existing worker and delivery tests and the adapter fake. Check the fake supports the SR-11 behaviours (timeout after acceptance, dropped responses).
2. **Plan:** at most 6 bullets. If the fake lacks a behaviour, extend the fake in test support code only.
3. **Tests first:** tests-only stage with injected clock, random and ID sources; run and show output. Report any product bug, do not patch.
4. **Implement:** no production code changes.
5. **Verify:** format, lint, typecheck, run the new tests ten times, audit.
6. **Self-review the diff:** only tests and fake extensions.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: explicit barriers (promises, latches) instead of sleeps, behaviour names with case IDs.
- Standards for this stage: `02-STANDARDS.md §S7` (determinism, flaky means fix), `§S6` (unique key, 409), `§S5` (timeouts, retries, no false success).
- **Anti-cheating:** no hard-coded expectations lifted from implementation output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test (never mock the delivery service or the database), no swallowed exceptions, no deleted tests or reduced assertions. Assert behaviour. Readable failures.
- Do not build: new retry logic, a message broker, chaos tooling, load tools.
- No new dependencies.
- Never edit or delete an existing test.
- Do not change production code or protected files.
- Fake provider only; never a live provider; disposable database only.

## Acceptance (done means)
- [ ] Items 1–9 each have a test named with case IDs
- [ ] FW-ST-02, FW-ST-03, FW-WH-02 covered and passing, or failures reported as findings
- [ ] Tests ran ten times in a row with no flake
- [ ] No sleeps; ordering controlled by barriers and the injected clock
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S7 determinism, S6 constraints exercised
- [ ] Diff contains only new tests and fake extensions
- [ ] No secrets or real data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If a race test still flakes after 3 focused attempts, stop. Report the ordering you intended, what happened and your hypothesis. Do not add sleeps or retries to hide it.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results (including the ten-run result), (3) case IDs covered, (4) new dependencies (none), (5) assumptions about the approved duplicate behaviour, (6) open questions and findings, (7) human review focus: barrier logic, fake provider behaviours. Propose `test: add concurrency and idempotency tests` and a PR description.

## Stop and ask if
The approved duplicate behaviour (SR-03, FW-06) is undefined; a test shows a duplicate message is possible and the fix would change scope; the provider's real idempotency support is unknown (FW-02).
