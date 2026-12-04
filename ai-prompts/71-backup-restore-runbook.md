# 71 — Backup, restore and incident runbook · Form2WhatsApp

**Stage:** Ship
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `70-deployment-staging.md`; a staging database with synthetic data exists
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (Backups, retention and recovery ownership; Minimal incident runbook), `docs/handover/HANDOVER.md`, `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3 breach readiness and retention, §S5), `_state/SPEC-LOCK.md`
**Anchor:** none
**Gate:** FW-07 (retention and backup retention), FW-09 (owner and recovery contact)
**Human inputs needed (human-only):** the client's backup owner and technical contact; the escalation contact and the Data Protection Board notification owner; approval of the backup retention (`BACKUP_RETENTION_DAYS`); counsel review of the breach steps
**Produces:** `docs/operations/RUNBOOK.md` (new file), a backup script and a restore script, a recorded restore drill in `docs/engineering/TEST_EVIDENCE.md`. Protected files: none.

## Role
You are a senior engineer writing and drilling Form2WhatsApp's backup, restore and incident runbook on staging, with synthetic data only.

## Context
- Proposed baseline until FW-07 and FW-09 close: daily encrypted PostgreSQL backups, seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Recovery point and time are not sold as an SLA (`DEPLOYMENT.md`).
- The client owner or technical contact owns database backups, WhatsApp account recovery and submission, consent and delivery retention.
- Incident cases in `DEPLOYMENT.md`: WhatsApp outage or expired token (pause delivery, preserve queued submissions, rotate or re-authorise, replay idempotently, verify no duplicates); spam or quota abuse (unpublish or rate-limit, preserve sanitized evidence, review submissions); respondent data exposure (revoke sessions and exports, stop public form and share, preserve sanitized evidence, notify the client owner); bad deploy or migration (stop worker and writes, compare version, roll back only if schema-compatible, else forward-fix or restore with approval).
- Baseline additions (`02-STANDARDS.md §S3`): breach steps let the client inform each affected respondent and the Data Protection Board without delay, with the detailed report due within 72 hours; audit entries and logs must answer what, when, how many, which data. These are technical steps for counsel to review, not legal advice.
- Restored backups hold answers and consent evidence; the retention job and erase script must be re-applied after a restore so erased data does not return.
- Cases: FW-SEC-04 (restore part).

## Task
1. Backup script: encrypted dump, retention rule from `BACKUP_RETENTION_DAYS`, written to a location separate from app credentials, logs counts only.
2. Restore script and procedure: restore into an isolated database, run integrity checks (row counts per table, a sample form → submission → consent → delivery chain), re-run the retention and erase steps, then discard.
3. Drill: back up staging, restore to an isolated database, verify, record date, duration, row counts, result and reviewer in the evidence register.
4. `docs/operations/RUNBOOK.md`: the four incident procedures above in numbered steps with commands, who decides, what to preserve, plus the breach-readiness section: queries that answer what, when, how many submissions and which data categories (audit-entry and delivery queries, no answers returned), notification steps by owner role, and the 72-hour report checklist marked for counsel review.
5. Record what only a human can do: contact notification, provider account recovery, production restore approval.

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, schema, audit entry design, retention and erase scripts.
2. **Plan:** at most 6 bullets (scripts, drill, runbook sections). Ask for the human inputs and stop.
3. **Tests first:** write a failing integration test for the integrity-check script (for example it must fail when a table is empty after restore) using a disposable database.
4. **Implement:** scripts and runbook only.
5. **Verify:** run the drill on staging; format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: shell or runtime scripts with clear failure exits, comments only for why.
- Standards for this stage: `02-STANDARDS.md §S5` (backups drilled and recorded, admin tasks as scripts), `§S3` (retention, breach readiness, backup retention documented), `§S1` (no answers in logs or runbook output).
- Do not build: a backup service, a monitoring stack, point-in-time recovery claims, an SLA, automatic breach notification emails.
- No new dependencies unless `_state/PLAN.md` names them.
- Never drop a database that is not a disposable test database. Never run a restore against production.
- Never put real backups, answers or secrets in the repo.
- Do not claim the product "is compliant"; mark legal steps for counsel review.
- Protected files: none.

## Acceptance (done means)
- [ ] Backup and restore scripts exist and run on staging
- [ ] Restore drill recorded: date, duration, row counts, chain check, result, reviewer
- [ ] Retention and erase steps re-applied after restore in the drill
- [ ] `docs/operations/RUNBOOK.md` has the four incident procedures and the breach-readiness section
- [ ] Breach queries return counts and categories only, never answers
- [ ] FW-SEC-04 restore part recorded
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S5 drill, S3 breach and retention
- [ ] Diff contains only this stage's work; no secrets
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If a restore fails verification after 3 focused attempts, stop and report the failure. Do not mark the drill passed.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: runbook steps for counsel, backup location and encryption. Propose `docs(ops): add backup, restore and incident runbook` and a PR description.

## Stop and ask if
FW-07 retention or backup period is missing; no encryption method is available on the host; a drill would touch production; the client has no named backup owner (FW-09).
