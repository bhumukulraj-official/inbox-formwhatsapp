# 53 — Negative, security and privacy tests · Form2WhatsApp

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes — mandatory. Do not read the implementation before writing the tests.**
**Run after:** `15`, `16`, `22`, `30` exist; run this in a new chat that has not seen the implementation
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (Roles and permissions, each feature's permission failure), `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S2, §S3), `_state/SPEC-LOCK.md`
**Anchor:** the test style of `15-auth-permissions.md` tests; read only route paths and test helpers, not business logic
**Gate:** FW-05 (limits), FW-07 (what must be absent from logs and exports)
**Human inputs needed:** human reviewer assigned to read every test written here
**Produces:** new security and privacy tests only. Protected files: none. Human-reviewed.

## Role
You are an independent security tester writing Form2WhatsApp's negative tests from the docs, not from the code.

## Context
- Roles: operator, public respondent, anonymous, worker, operator of another business (`PILOT_SPEC.md` §2). Respondent and worker cannot read submissions or change the destination; cross-business access is denied.
- Hidden data: respondent answers, consent evidence, recipient number, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_WEBHOOK_SECRET`, `SESSION_SECRET` must never appear in logs, errors, public pages, responses to the public or exports.
- Public surface: the published form and a create-only submission endpoint (`ARCHITECTURE.md`). Everything else needs a session.
- Webhook: signature over the raw body, de-duplicate by event ID.
- Input limits: long text, malformed phone and email, HTML and script content (`TESTING_STRATEGY.md`).
- Abuse: rate limit, quota, spam control.
- Cases: FW-SEC-01, FW-SEC-02, FW-SEC-03, FW-WH-01, plus negative sides of FW-F1-F, FW-F2-F, FW-F3-F, FW-F4-F.
- EXTERNAL_FETCH is not applicable: no user-supplied URLs exist. Assert there is no endpoint that fetches one.

## Task
Write tests, from the docs only, covering:
1. **Role × action matrix:** each of the five roles against edit form, publish, unpublish, read submission list, read submission detail, read delivery, retry delivery, change destination, submit form, call webhook. Expected denial status per `16`'s envelope (401, 403 or 404 as `_state/PLAN.md` records).
2. **Cross-business:** operator of business B against business A's form, version, submission, consent, delivery by ID.
3. **Hidden fields:** public responses, error responses and the published page contain no answers, consent evidence, recipient, tokens or other submissions' data.
4. **Log redaction:** run a submission, a rejection, a webhook and a failed delivery while capturing log output; assert no answer value, recipient, token or secret appears.
5. **Malformed input:** over-long text, wrong types, extra fields, huge payload, malformed phone and email, HTML and script in labels, options, consent text and answers; assert text rendering and rejection.
6. **Session and CSRF:** operator mutations without CSRF token fail; logged-out session cannot be reused; login failure messages do not reveal whether the user exists; login rate limit applies.
7. **Webhook forgery:** unsigned, wrong secret, altered body, replayed event.
8. **Abuse limits:** rate limit, quota and honeypot or approved spam control exercised.
9. **Consent:** server rejects a submission when consent is false, absent or a non-boolean, even if the client form was bypassed.

## Process
1. **Explore (read-only):** read the attached docs and only the route list and test helpers. Do not open service or domain implementation files.
2. **Plan:** at most 6 bullets (matrix, fixtures, risks).
3. **Tests first:** tests-only stage; write them, run them, show output. Failures are findings, listed for human review, not patched.
4. **Implement:** no production code changes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** only test files.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour names with case IDs, small fixture builders, no copied expectations from code.
- Standards for this stage: `02-STANDARDS.md §S1` (all rules relevant to access, validation, webhook, logging, abuse), `§S2` (security-critical tests written from the docs in a fresh chat and human-reviewed), `§S3` (consent enforced server-side, no answers in logs).
- **Anti-cheating:** no hard-coded expectations lifted from implementation output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertions. Assert behaviour. Readable failures.
- Do not build: scanners, penetration tooling, new features, tests against production or the live provider. Do not claim the product "is secure".
- No new dependencies.
- Never edit or delete an existing test.
- Do not change production code or protected files.
- Payloads are synthetic; fake tokens only; never real secrets.

## Acceptance (done means)
- [ ] Every item 1–9 above has tests named with case IDs
- [ ] The role × action matrix has no empty cell
- [ ] Failures listed as findings with doc references; none patched here
- [ ] Format, lint, typecheck, tests and audit pass for all tests that should pass
- [ ] Standards checks: S1 access, validation, webhook, logging; S3 consent
- [ ] Diff contains only new test files
- [ ] No real secrets or personal data in fixtures
- [ ] `_state/PROGRESS.md` updated (FW-SEC-01 to FW-SEC-03, FW-WH-01 test files)
- [ ] A human has been told which tests need their review

## Failure budget
If tests cannot run after 3 focused attempts, stop and report. Do not weaken an assertion to get a pass; do not open implementation files to copy behaviour.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) findings (failing tests with doc references), (7) human review focus: every test in this stage. Propose `test(security): add negative access, privacy and abuse tests` and a PR description.

## Stop and ask if
A doc rule is ambiguous (for example 403 versus 404 for cross-business); a test would need production data; you feel the need to read the implementation to proceed.
