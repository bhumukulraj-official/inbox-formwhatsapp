# 39 — Privacy, consent and retention hooks · Form2WhatsApp

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md`, `35-background-work.md`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` ("Conceptual data model", "Security and privacy model"), `docs/architecture/ADR.md` ADR-002, `docs/operations/DEPLOYMENT.md` (Backups, retention and recovery ownership), `docs/engineering/TESTING_STRATEGY.md` (FW-SEC-02), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S1), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the `22` submission service and its tests
**Gate:** FW-04 (consent wording and evidence retention), FW-07 (retention periods, sensitive fields), SR-06 (minors), SR-07 (withdrawal, access, erasure route)
**Human inputs needed:** approved retention periods for submissions, consent records and deliveries; grievance contact; the owner's withdrawal route; approval to treat all answers as sensitive
**Produces:** data-inventory source file, notice rendering check, retention job, erase script, withdrawal stop rule, tests. Protected files: none.

## Role
You are a senior engineer on Form2WhatsApp adding the technical hooks that let the client meet its consent and retention duties, without claiming compliance.

## Context
- Personal data: respondent answers, consent evidence (`textVersion`, `checkedAt`, pseudonymous evidence), operator accounts, the configured recipient number. WhatsApp provider and hosting are processors (`02-STANDARDS.md §S3`).
- Consent is required server-side and evidence is retained (FW-SEC-02). Wording is the client's (FW-04); notice must itemise data, purpose, how to withdraw, exercise rights and complain.
- Retention env: `SUBMISSION_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`; actual periods come from FW-07. Submission, consent and delivery retention and deletion need written agreement.
- Withdrawal must stop the processing it covered: with one fixed internal recipient (SR-01) this means a respondent's pending deliveries are cancelled and later reads are limited as the owner decides (SR-07).
- No respondent accounts or self-service portal (ADR-003). Rights are operator-run.
- Minors: unresolved (SR-06); if minors can respond this stage stops.
- Case IDs: FW-PV-01, FW-SEC-02 (retention of consent evidence, log exclusion).

## Task
1. A machine-readable data inventory (one file) listing each data kind, purpose, table and column, retention rule and processor; the handover prompt reads it.
2. Notice check: a test that the hosted form shows the notice, the specific purpose, a grievance contact and withdrawal instructions, taken from approved text; fails if consent text is empty.
3. Retention job registered into the worker hook from `35`: deletes or anonymises submissions older than the approved period, keeps audit entries with no answers, idempotent, logs counts only, dry-run flag.
4. Erase script (one-off admin script, not an endpoint): erase a submission by ID or by respondent identifier, including pending delivery cancellation, writing an `AuditEntry` with no answers.
5. Withdrawal stop rule: cancel not-yet-sent deliveries for an erased or withdrawn submission; already-sent messages are listed in the audit entry for the owner.
6. Minimal masking: operator list views show answers only on the detail page (as built in `22`); verify and test.

## Process
1. **Explore (read-only):** read attached docs and anchors. Find the worker hook.
2. **Plan:** at most 6 bullets. Stop and ask if FW-07 periods or SR-07 route are unapproved.
3. **Tests first:** `FW-PV-01 retention job removes submissions past the period and keeps younger ones`; `FW-PV-01 erase script removes answers and cancels pending delivery`; `FW-PV-01 withdrawal stops unsent delivery`; retention job is idempotent; dry run changes nothing; notice test; audit entry holds no answers; script refuses production without an explicit flag the owner approves. Show failures.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure date-cutoff function, thin job, no clever abstractions.
- Standards for this stage: `02-STANDARDS.md §S3` (notice, consent record, retention, rights, minors gate, breach readiness hooks), `§S1` (no answers in logs, audit without answers), `§S6` (UTC timestamps).
- Do not build: respondent self-service portal, accounts, cookie banners, analytics, export tool, automatic legal text, a "compliant" badge or any claim of legal compliance.
- No new dependency unless `_state/PLAN.md` names it.
- Never weaken or delete existing tests. Never run destructive scripts against a non-disposable database.
- Never invent retention periods or consent wording; leave labelled placeholders from `_state/SPEC-LOCK.md`.
- Do not change protected files.

## Acceptance (done means)
- [ ] FW-PV-01 covered: retention job, erase script and withdrawal stop rule, each with tests on real PostgreSQL
- [ ] Notice test passes with approved text; placeholder text fails the test when `NODE_ENV` is production-like
- [ ] Retention job idempotent and dry-run tested
- [ ] Audit entries contain no answers; logs hold counts only
- [ ] Data inventory file exists and covers every personal data kind
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S3 retention, notice and consent; S1 redaction test
- [ ] Diff contains only privacy work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: deletion queries, erase script, notice text source. Propose `feat(privacy): add retention job, erase script and data inventory` and a PR description noting items for counsel.

## Stop and ask if
FW-07 periods are missing; SR-06 says minors may respond; the owner wants exports or a respondent portal; consent text is absent; a deletion would run against real data.
