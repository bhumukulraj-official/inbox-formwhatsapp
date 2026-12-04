# 50 — Unit test gap pass · Form2WhatsApp

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23`, `30`, `35`, `39`; coverage tooling from `12` works
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 "State and action rules", `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the F1 validator tests listed in `_state/PLAN.md`
**Gate:** none
**Human inputs needed:** none
**Produces:** new unit tests only (existing tests are add-only). Protected files: none.

## Role
You are a senior engineer finding and closing untested logic in Form2WhatsApp's domain modules, without touching production code to make tests pass.

## Context
- Pure domain modules: form-schema validator (F1), slug and publish rules (F2), answer validator and quota check (F3), delivery state machine, failure classifier and backoff (F4), idempotency-key builder, redaction (16), retention cutoff (39).
- State flow: `draft → published → submitted → validated → delivered_or_retry`; delivery statuses `pending|retry|delivered|failed_permanent` (SR-09). Every legal and illegal transition is a case: FW-ST-01.
- Legal rules to prove: valid publish only `draft → published`; edit after publish creates a new draft; invalid, spam or quota rejection never reaches `validated`; `delivered` only with provider evidence; permanent failure needs operator action; the same key never yields a second message.
- Idempotency key is submission + destination + template version (`docs/architecture/ARCHITECTURE.md`).
- Coverage reports find gaps; they are not a score to chase.

## Task
1. Run the coverage report; list every untested branch in domain modules.
2. Add unit tests for each gap, plus a transition matrix test: every pair of (state, event) for the Form, Submission and Delivery machines, asserting allowed or rejected (FW-ST-01).
3. Add property-based tests, if the stack's test tooling supports them without a new dependency, for: key stability (same inputs, same key; different template version, different key), backoff never exceeds the cap or goes backwards, validator never accepts duplicate field keys.
4. Record production bugs found as failing tests marked in the report; do not fix them here (`90-bugfix.md` does).

## Process
1. **Explore (read-only):** read domain modules and existing tests; run coverage.
2. **Plan:** at most 6 bullets (gaps, tests, risks).
3. **Tests first:** this stage is tests-only; write them, run them and show the output.
4. **Implement:** no production code changes. If a test fails for a real bug, stop and report.
5. **Verify:** format, lint, typecheck, full unit suite, audit.
6. **Self-review the diff:** only test files; list anything else.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour names with case ID, arrange–act–assert, tiny fixture builders, injected clock and random.
- Standards for this stage: `02-STANDARDS.md §S7` (pyramid, determinism, every transition tested, property tests where available, coverage as a finder).
- **Anti-cheating:** no hard-coded expected values copied from the implementation output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details. Failure messages must be readable.
- Do not build: new features, new modules, UI tests, network tests.
- No new dependencies; if property-based testing needs one, stop and ask (name, registry link, age, licence, reason).
- Never edit or delete an existing test.
- Do not change production code or protected files.
- Fixtures use synthetic respondents and fake phone numbers only.

## Acceptance (done means)
- [ ] Coverage report shows every branch of the listed domain modules exercised, or each exception is listed with a reason
- [ ] FW-ST-01 transition matrix covers every legal and illegal pair for the three machines
- [ ] Property tests added where available, or the gap noted
- [ ] Test count and assertion count only went up
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S7 determinism (no sleeps, injected clock)
- [ ] Diff contains only new tests
- [ ] No secrets or real data in fixtures
- [ ] `_state/PROGRESS.md` updated (FW-ST-01 status with test file)

## Failure budget
If the same test still fails after 3 focused attempts, stop. Report what you tried, what you observed and your best hypothesis about the product bug. Do not alter the test to match the bug.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions and any suspected bugs, (7) human review focus: transition matrix expectations versus the docs. Propose `test: add domain unit test gap coverage` and a PR description.

## Stop and ask if
A test reveals behaviour that contradicts the docs; a legal transition is undefined in the docs; a mocking shortcut seems necessary; coverage tooling is missing.
