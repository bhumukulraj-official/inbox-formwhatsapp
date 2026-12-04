# 52 — End-to-end acceptance journeys · Form2WhatsApp

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`; browser-test tool from `12` is wired; the app, worker and a provider fake can start together
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Feature acceptance cases), `docs/product/PRD.md` (Main user journey), `docs/product/PILOT_SPEC.md` §2, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S4), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** `20`–`23` page and route tests
**Gate:** FW-09 (representative fixtures and signatory; synthetic fixtures are used until FW-09 closes)
**Human inputs needed:** FW-09 synthetic fixtures if the client supplies them
**Produces:** browser tests for three journeys only, test data builders. Protected files: none.

## Role
You are a senior engineer writing the smallest set of end-to-end tests that prove Form2WhatsApp's critical journeys in a browser.

## Context
- Journeys (three, no more):
  - **J1 happy path:** operator logs in, builds a form with text, phone, email and select fields, publishes it, a respondent opens the hosted slug, checks the unchecked consent box, submits, the worker delivers via the provider fake, the operator sees the submission and a "Delivered" status with provider ID. Covers FW-F1-P, FW-F2-P, FW-F3-P, FW-F4-P.
  - **J2 failure and retry:** respondent submits without consent and sees an error; a second valid submission is delivered with the fake returning a transient failure, the operator sees "Retrying" with evidence, the fake recovers, the retry produces one logical message. Covers FW-F3-F (visible part), FW-F4-F (visible part).
  - **J3 permission wall:** a signed-out visitor and a respondent cannot open operator pages or read submissions; a draft slug returns not found. Covers FW-SEC-01 (visible part), FW-F2-F (draft not public).
- Everything else is proven at unit or integration level and is not repeated here (`02-STANDARDS.md §S7`).
- Provider is always the HTTP-boundary fake; time is controlled, not slept.
- Statuses shown to the operator: "Pending", "Retrying", "Delivered", "Needs review".

## Task
Write three browser tests whose names embed case IDs, for example `J1 FW-F1-P FW-F2-P FW-F3-P FW-F4-P operator publishes, respondent submits, delivery shows delivered`. Start the web app, worker and fake provider in the test setup against a disposable database seeded with synthetic data. Use role-based and label-based selectors, no CSS-class or XPath selectors. Use waits on observable state (an element, a response), never fixed sleeps. Run axe on each screen visited in J1 and fail on violations.

## Process
1. **Explore (read-only):** read `20`–`23` tests and the app routes. Confirm the three journeys against `TESTING_STRATEGY.md`.
2. **Plan:** at most 6 bullets (setup, journeys, data, risks).
3. **Tests first:** tests-only stage; write them, run them and show the output. Report product bugs found; do not patch.
4. **Implement:** no production code changes.
5. **Verify:** format, lint, typecheck, e2e run three times with no flake, audit.
6. **Self-review the diff:** only e2e tests and builders.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: user-visible selectors, one journey per test, small data builders.
- Standards for this stage: `02-STANDARDS.md §S7` (small E2E set, deterministic, no sleep), `§S4` (axe on key screens, keyboard path in J1 for the consent checkbox and submit).
- **Anti-cheating:** no hard-coded expected values lifted from implementation output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the app under test, no swallowed exceptions, no deleted tests or reduced assertions. Assert visible behaviour. Readable failures.
- Do not build: more journeys, visual regression suites, cross-browser matrices beyond the plan's list, load tests, tests against live WhatsApp.
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit or delete an existing test.
- Never run against a non-disposable database or real provider.
- Do not change production code or protected files.
- Use synthetic respondents and fake phone numbers only; never real client fixtures until the client approves them (FW-09).

## Acceptance (done means)
- [ ] Three journeys pass: J1 (FW-F1-P, FW-F2-P, FW-F3-P, FW-F4-P), J2 (visible parts of FW-F3-F, FW-F4-F), J3 (visible parts of FW-SEC-01, FW-F2-F)
- [ ] Each test name embeds the case IDs it proves
- [ ] axe run clean on J1 screens
- [ ] Three consecutive full runs with no flake
- [ ] No fixed sleeps; no CSS or XPath selectors
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S7 small set, S4 axe
- [ ] Diff contains only e2e tests and builders
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If a journey still fails or flakes after 3 focused attempts, stop. Report what you observed and your hypothesis. Do not add a retry loop or sleep to hide it.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions and suspected bugs, (7) human review focus: selectors, setup of the fake provider, assertions on statuses. Propose `test(e2e): add acceptance journeys` and a PR description.

## Stop and ask if
A journey would need the real provider; the browser tool cannot run in the sandbox; FW-09 fixtures include real personal data; a fourth journey seems necessary.
