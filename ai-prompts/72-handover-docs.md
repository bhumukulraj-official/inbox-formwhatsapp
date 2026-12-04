# 72 — Handover docs · Form2WhatsApp

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `55`, `63`, `70`, `71`; the final code is on the branch to be handed over
**Attach / @-reference:** `docs/handover/HANDOVER.md` (Deliverable register, Product-specific artifacts, Source and access transfer procedure), `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S8, §S13), `_state/PROGRESS.md`, the data inventory from `39`, `docs/handover/DEPENDENCIES.md`, `docs/operations/RUNBOOK.md`
**Anchor:** none
**Gate:** FW-09 (named signatory), FW-10 (tax, revisions, warranty, support, IP)
**Human inputs needed:** support contact, production URL (if any), observability destination (the docs list these as not supplied); the client's names for owners
**Produces:** `docs/handover/AS_BUILT.md`, `docs/handover/DATA_INVENTORY.md`, `docs/handover/SECRETS_AND_ROTATION.md`, `docs/handover/KNOWN_LIMITATIONS.md` (all new), `CHANGELOG.md` update. Protected files: none; `docs/handover/HANDOVER.md` and `internal-files/` stay read-only.

## Role
You are a senior engineer documenting what Form2WhatsApp actually is, from the final code, for the client's technical contact.

## Context
- Write facts from the code. Describe what exists, not what was intended. Where behaviour differs from the planning docs, say so and link the approved deviation or ADR.
- Handover items from `HANDOVER.md`: source repository and notices, F1–F4 workflow evidence, staging or live app and worker, database and migrations with a tested restore, WhatsApp destination and credentials (client-owned, rotated), operational transfer (commands, worker, monitoring, backup owner, incident runbook), named signatory.
- Data inventory: respondent answers, consent evidence, operator accounts, recipient number, delivery records; processors: hosting, PostgreSQL host, WhatsApp provider, spam provider if any; retention periods as approved in FW-07 (do not invent).
- Secrets: `SESSION_SECRET`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_WEBHOOK_SECRET`, `DATABASE_URL`; each needs an owner and rotation steps; rotate at handover and after the developer's access is removed.
- Truthful description until real evidence and acceptance exist: "proposed Form2WhatsApp single-destination pilot for one coaching/lead-gen operator" becomes a factual description only per the evidence register.
- Out of scope in the product and therefore listed as limitations: Sheets and email adapters, uploads, conditional logic, multi-business, exports, SLA.

## Task
Write the four new handover documents and update `CHANGELOG.md` in Keep a Changelog 1.1.0 format (version `0.x` until acceptance):
1. `AS_BUILT.md`: architecture as built (modules, tables, status vocabulary, delivery worker behaviour, webhook flow), exact run, test, lint, migrate, worker and deploy commands taken from `AGENTS.md` and `package.json`, environment variable list with purpose (no values), ADR list.
2. `DATA_INVENTORY.md`: each data kind, purpose, table and column, retention, access, processors, sensitive handling; erase and retention procedures.
3. `SECRETS_AND_ROTATION.md`: each secret, owner, where stored, rotation steps, what breaks if missed (for example expired token).
4. `KNOWN_LIMITATIONS.md`: open items, unapproved assumptions (SR-xx still unapproved), cases `NOT RUN`, provider mode used, anything excluded by `docs/product/SCOPE.md`.
5. Include a **legal and compliance review list** for counsel, without any claim of compliance.

## Process
1. **Explore (read-only):** read the code, scripts, migrations, evidence register, `_state/SPEC-LOCK.md` and the data inventory.
2. **Plan:** at most 6 bullets (documents, sources, gaps). Ask for the missing human inputs.
3. **Tests first:** not applicable. Verify every command you document by running it and every claim by locating the code.
4. **Implement:** write the docs and `CHANGELOG.md`.
5. **Verify:** each documented command runs; each stated behaviour has a code reference; format check passes.
6. **Self-review the diff:** only the listed files; remove marketing wording.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: short factual sentences, tables, exact commands.
- Standards for this stage: `02-STANDARDS.md §S13` (as-built documentation, handover pack contents), `§S3` (data inventory, processors, retention, rights), `§S8` (SemVer `0.x`, changelog).
- Do not build or change code. Do not edit `docs/handover/HANDOVER.md`, `docs/engineering/TESTING_STRATEGY.md`, other planning docs or `internal-files/`.
- No new dependencies.
- Never edit or delete tests.
- Do not state the product is "built", "provider-approved", "delivered", "accepted", "compliant" or "secure" unless evidence rows say so; never mark anything accepted or paid.
- No real secrets, answers, phone numbers or production URLs invented; use `NOT SUPPLIED` for missing items.
- Protected files: none.

## Acceptance (done means)
- [ ] Four new handover documents exist and cite the code or scripts they describe
- [ ] Every documented command was run and works
- [ ] Data inventory covers every personal data kind in the code and lists processors
- [ ] Secrets list shows each secret, owner and rotation steps
- [ ] Known limitations list includes every `NOT RUN` case, unapproved assumption and excluded item
- [ ] Counsel review list present with no compliance claim
- [ ] `CHANGELOG.md` updated in Keep a Changelog format
- [ ] Format check passes; diff contains only documents
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If a command in the docs fails after 3 focused attempts, record it as a known limitation and stop. Do not document a command you could not run.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs referenced with statuses, (4) new dependencies (none), (5) assumptions, (6) open questions and `NOT SUPPLIED` items, (7) human review focus: limitations list, counsel list, secrets table. Propose `docs(handover): add as-built, inventory, secrets and limitations` and a PR description.

## Stop and ask if
The code differs from the planning docs in a way the owner has not approved; a data kind appears in code that the inventory lacks; a statement would claim acceptance or compliance; the support contact is missing.
