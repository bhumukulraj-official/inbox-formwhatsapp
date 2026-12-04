# 15 — Auth and permissions · Form2WhatsApp

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `14-data-model.md` (Business, Operator tables exist)
**Attach / @-reference:** `docs/architecture/ADR.md` ADR-003, `docs/architecture/ARCHITECTURE.md` ("Security and privacy model"), `docs/product/PILOT_SPEC.md` §2 (Roles and permissions), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** SR-02 (operator provisioning, login method), SR-08 (one form per business)
**Human inputs needed:** approved login method; none else
**Produces:** operator auth, session handling, CSRF, login rate limit, authorization helpers, admin script to create an operator, denial-path tests. Protected files touched: none.

## Role
You are a senior engineer implementing operator authentication and server-side authorization for a Next.js app with a public form.

## Context
- Roles: **operator** (builds, publishes, configures destination, reviews submissions and deliveries, retries); **public respondent / anonymous** (view published form, create-only submit); **worker/service** (validates and delivers, cannot edit form or destination, cannot mark success without provider evidence) (`PILOT_SPEC.md` §2).
- ADR-003: maintained operator auth, secure sessions, business-scoped authorization. No public admin or submission dashboard. No respondent accounts.
- Public surface: published form read and submission create only; nothing else is reachable without a session.
- Webhook route is not session-authenticated; it is signature-authenticated (built in `30`).
- Case IDs here: FW-SEC-01 (access matrix), FW-F1-F, FW-F2-F, FW-F3-F, FW-F4-F permission failures.
- Business is single (pilot) but every query still carries `businessId`.

## Task
Implement: login with a maintained auth library (named in `_state/PLAN.md`) and Argon2id password hashing; session cookie `HttpOnly`, `Secure`, `SameSite`; session rotation at login and server-side invalidation at logout; CSRF protection on every cookie-authenticated mutation; login rate limit with generic failure message; a `requireOperator` guard that returns the operator and `businessId`; a `scopeToBusiness` pattern used by every query; a service-actor type for the worker that can only run delivery operations; a one-off admin script `create-operator` (not an HTTP endpoint) that reads the password from the terminal prompt, not a command argument. Write the permission matrix as a test table: each role (operator, respondent, anonymous, worker, operator of another business) against each action (edit form, publish, unpublish, read submissions, read deliveries, retry, change destination, submit) with expected 200/401/403/404.

## Process
1. **Explore (read-only):** read attached docs, route layout and any existing guard code. Find the closest module to imitate.
2. **Plan:** at most 6 bullets. If SR-02 is unapproved, stop and ask.
3. **Tests first:** write failing tests for the permission matrix and for auth behaviour: wrong password fails with the same message as unknown user; session cookie flags; CSRF-less mutation rejected with 403; logout invalidates the session server-side; rate limit returns 429 after the configured attempts. Show them fail.
4. **Implement:** guards in plain functions, route handlers thin.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unused auth options; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: guard functions named for the role, no class hierarchy, errors via the shared envelope when `16` exists (until then, plain 401/403 responses).
- Standards for this stage: `02-STANDARDS.md §S1` (access control deny by default, auth and sessions, CSRF, logging of login failure and access denied without personal data), `§S6` (401/403/404 usage).
- Do not build: self-signup, password reset UI, OAuth or social login, magic links (unless SR-02 changes), multi-business switching, roles beyond those in the docs, respondent accounts, API tokens.
- No new dependencies except the auth library named in the plan; verify it first (`02-STANDARDS.md §S2`).
- Never weaken or delete existing tests.
- No password, session ID or token in logs, error messages or test output.
- Cross-business access returns 404 or 403 consistently; choose one and record it in `_state/PLAN.md`.
- Admin script must refuse to run when the environment is production.

## Acceptance (done means)
- [ ] Permission matrix tests cover every role/action cell and pass (FW-SEC-01, denial parts of FW-F1-F, FW-F2-F, FW-F3-F, FW-F4-F)
- [ ] Cookie flags, rotation, logout invalidation and CSRF rejection each tested
- [ ] Login rate limit tested; generic failure message verified
- [ ] Argon2id hashing verified in a test (hash prefix, not plaintext)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S1 access control denial tests, S1 session tests, S1 log-redaction check for login events
- [ ] Diff contains only this stage's work
- [ ] No secrets or real emails in fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check fails after 3 focused attempts, stop. Report what you tried, what you observed and your hypothesis. Do not loosen a guard or weaken a test.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (auth library only), (5) assumptions, (6) open questions, (7) human review focus: guard code, cookie settings, CSRF logic, admin script, permission matrix tests. Propose `feat(auth): add operator login and business scoping` and a PR description.

## Stop and ask if
SR-02 is not approved; the auth library cannot meet cookie or CSRF requirements; the docs seem to require a public status page or respondent login; a request would store credentials outside the environment.
