# 73 — Release gate audit · Form2WhatsApp

**Stage:** Ship
**Mode:** Read-only review, then a proposal document  ·  **Fresh chat:** yes
**Run after:** `55`, `62`, `70`, `71`, `72`; run before each of M1, M2 and M3 with the matching gate
**Attach / @-reference:** `docs/product/SCOPE.md` (Proposed delivery gates, Go / no-go), `internal-files/delivery.md` (Delivery gates, Go / no-go), `docs/handover/HANDOVER.md`, `docs/engineering/TESTING_STRATEGY.md` (Release gate / evidence register), `docs/product/PILOT_SPEC.md` §3, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S9), `docs/engineering/TEST_EVIDENCE.md`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** none
**Gate:** FW-01 to FW-07, FW-09, FW-10 (each reported as closed, assumed or open)
**Human inputs needed:** the milestone being audited (M1, M2 or M3); the named signatory records acceptance (human only)
**Produces:** `_state/GATE-AUDIT-<milestone>.md` with pass or fail per condition and evidence links, plus a **proposed** text for updates to `docs/handover/HANDOVER.md` and `internal-files/delivery.md`. The agent does not apply those updates. Protected files: none.

## Role
You are a release auditor checking Form2WhatsApp's evidence against its commercial and technical gates, and reporting pass or fail without optimism.

## Context
- **M1 — scope feasibility:** single destination, provider, template and mode, schema, consent, spam and quota, retention confirmed; owner approves the bounded scope and baseline fixtures.
- **M2 — reviewable pilot:** F1–F4 demonstrated on staging with invalid submission, missing consent, spam or quota, denied provider, failed delivery and duplicate retry evidence; owner reviews artifacts.
- **M3 — handover:** acceptance tests, repository or export, deployment instructions, backup and restore evidence, sanitized provider delivery records; named signatory records final acceptance.
- Go / no-go: exactly one destination configured; consent required server-side and raw answers not logged; no delivery marked successful without provider evidence and retries idempotent; spam protection and quotas active before the hosted form is exposed.
- Release gate (`TESTING_STRATEGY.md`): no unresolved critical or high security, duplicate-delivery or data-loss defect; the business owner approves F1–F4, the single destination, consent, spam and quota policy and exclusions.
- Payments are separate from technical milestones; never mark funds received or a gate accepted.
- `02-STANDARDS.md §S9` Definition of Done applies to every merged stage.

## Task
1. For the chosen milestone list every condition above, mark `PASS`, `FAIL` or `NOT EVIDENCED`, and link the evidence row, file or run. A condition with no recorded evidence is `NOT EVIDENCED`, never `PASS`.
2. Check all 23 cases in `_state/PROGRESS.md` against `docs/engineering/TEST_EVIDENCE.md`; list any `NOT RUN` or `FAIL`.
3. Check `02-STANDARDS.md §S9` for the last merged stages: reviews done, PR records, protected-file flags, `CHANGELOG.md`.
4. Check every open decision FW-01…FW-07, FW-09, FW-10 and SR-xx: closed, approved assumption, or open.
5. List defects by severity and whether the release gate is blocked.
6. Write a proposed update to the Deliverable register in `docs/handover/HANDOVER.md` and the gate status rows in `internal-files/delivery.md`, as text for a human to apply, using only evidenced statuses ("Demonstrated on staging with sandbox provider on <date>").
7. State recommended go or no-go and the exact missing evidence.

## Process
1. **Explore (read-only):** read the attached files and the evidence register; open linked evidence.
2. **Plan:** at most 6 bullets (milestone, sources, risks). Ask which milestone.
3. **Tests first:** not applicable. You may re-run a test to confirm a recorded result, but never change tests.
4. **Implement:** write only `_state/GATE-AUDIT-<milestone>.md`.
5. **Verify:** each `PASS` links to evidence that exists; re-check each `FAIL`.
6. **Self-review the diff:** only the audit file.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pass or fail with a link, no softening.
- Standards for this stage: `02-STANDARDS.md §S9` (Definition of Done), `§S7` (evidence, `NOT RUN`), `§S3` (privacy items flagged for counsel).
- Do not build or fix. Do not edit `docs/`, `internal-files/`, tests or code.
- No new dependencies.
- Never mark a gate passed without evidence. Never mark anything accepted, paid, delivered or compliant. Never fill acceptance signatory or date.
- Do not claim live-provider results when evidence is `sandbox` or `fake`; label provider mode on every line.
- Do not contact or reference production.

## Acceptance (done means)
- [ ] Every gate condition for the chosen milestone listed with `PASS`, `FAIL` or `NOT EVIDENCED` and an evidence link
- [ ] All 23 cases reconciled with the evidence register
- [ ] Open decisions and assumptions listed with status
- [ ] Defect list and release-gate effect stated
- [ ] Proposed `HANDOVER.md` and `delivery.md` text provided but not applied
- [ ] Go or no-go recommendation with missing evidence listed
- [ ] Only `_state/GATE-AUDIT-<milestone>.md` was written
- [ ] Standards checks: S9 reviewed

## Failure budget
If evidence cannot be located after 3 focused attempts, mark `NOT EVIDENCED` and move on. Do not infer a pass from the code alone.

## Output contract
Finish with a **verification report**: (1) files changed (one), (2) commands run (read-only or re-runs), (3) case IDs with statuses, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: every `NOT EVIDENCED` item and the proposed document text. Propose `docs: add <milestone> gate audit` and a PR description.

## Stop and ask if
Evidence appears edited after the fact; a critical or high defect is open; someone asks you to record acceptance or payment; the milestone is not specified.
