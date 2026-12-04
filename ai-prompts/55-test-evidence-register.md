# 55 — Test evidence register · Form2WhatsApp

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50`–`54`, `56`, `57` have been run (this can be re-run before M2 and M3)
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Release gate / evidence register), `docs/handover/HANDOVER.md` (Acceptance evidence), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S9), `_state/PROGRESS.md`, `_state/PLAN.md`
**Anchor:** none
**Gate:** FW-09 (named reviewer and signatory; fixture IDs)
**Human inputs needed:** a named human reviewer for the register's reviewer column; staging evidence for FW-SEC-04 comes from `70` and `71`
**Produces:** `docs/engineering/TEST_EVIDENCE.md` (new file) only, plus `_state/PROGRESS.md` updates. Protected files: none changed; `docs/engineering/TESTING_STRATEGY.md` is read-only.

## Role
You are a senior engineer recording what was actually run for Form2WhatsApp, without claiming anything that was not executed.

## Context
- Required record per `TESTING_STRATEGY.md`: test ID, fixture ID, environment, provider mode, result, timestamp, reviewer. Also: submission evidence (schema version, consent evidence, validation, spam, quota outcome, sanitized submission ID), delivery evidence (destination and template version, sanitized provider status, retry and idempotency result), handover (accepted limitations, retention owner, client signatory).
- All current results in the docs are **NOT RUN**; this stage turns them into recorded runs.
- Provider mode must be labelled `fake`, `sandbox` or `live`. Live evidence is never produced by this stage.
- 23 cases are tracked in `_state/PROGRESS.md`: FW-F1-P/F, FW-F2-P/F, FW-F3-P/F, FW-F4-P/F, FW-ST-01 to FW-ST-04, FW-SEC-01 to FW-SEC-04, FW-WH-01 to FW-WH-03, FW-AU-01, FW-PV-01, FW-A11Y-01, FW-PERF-01.
- The release gate: no unresolved critical or high security, duplicate-delivery or data-loss defect; the owner approves F1–F4, destination, consent, spam, quota and exclusions.
- Submission IDs and delivery IDs in evidence are sanitized or opaque; no answers.

## Task
1. Run the complete suite (unit, integration, e2e, a11y, performance smoke commands from `AGENTS.md`) and capture the exact output summary and timestamps.
2. Create `docs/engineering/TEST_EVIDENCE.md` with a table row per case ID: test file and name, fixture ID, environment (`local`, `ci`, `staging`), provider mode, result (`PASS`, `FAIL`, `NOT RUN`), timestamp, reviewer (blank until a human signs), notes. Cases not run (for example FW-SEC-04 before staging) stay `NOT RUN`.
3. Add the three evidence sections (submission, delivery, handover) with sanitized samples from synthetic runs.
4. Add a defect list from earlier stages with severity and status.
5. Update `_state/PROGRESS.md` case statuses to match exactly.
6. State the release-gate position in plain words: which gate conditions have evidence and which do not.

## Process
1. **Explore (read-only):** read the evidence format in `TESTING_STRATEGY.md` and the case list; find each test by name search.
2. **Plan:** at most 6 bullets (commands, mapping, gaps).
3. **Tests first:** not applicable; do not write or change tests. A missing test for a case is reported as `NOT RUN` with the gap.
4. **Implement:** run commands, then write the register from real output.
5. **Verify:** every `PASS` has a real run timestamp and test name that exists; re-run any case you doubt.
6. **Self-review the diff:** only the register file and `_state/PROGRESS.md`.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, short rows, no marketing wording.
- Standards for this stage: `02-STANDARDS.md §S7` (evidence format, `NOT RUN` rule), `§S9` (done means demonstrated), `§S3` (no personal data in evidence).
- Never claim a pass without a recorded run in this session or a cited CI run. Never fill the reviewer column with a name you were not given.
- Do not build or fix anything; defects found go to the defect list for `90-bugfix.md`.
- Do not edit `docs/engineering/TESTING_STRATEGY.md`, `docs/handover/HANDOVER.md` or `internal-files/`.
- No new dependencies.
- Never edit or delete tests.
- Provider mode `live` is forbidden here.
- No answers, recipient numbers, tokens or real fixtures in the register.

## Acceptance (done means)
- [ ] `docs/engineering/TEST_EVIDENCE.md` has one row for each of the 23 case IDs
- [ ] Each `PASS` row cites a real test name, timestamp, environment and provider mode
- [ ] `NOT RUN` rows list why (for example staging not yet deployed)
- [ ] Submission, delivery and handover evidence sections present and sanitized
- [ ] Defect list present with severity
- [ ] `_state/PROGRESS.md` matches the register
- [ ] Format, lint and a full test run recorded
- [ ] Release-gate position stated without claiming acceptance
- [ ] Diff contains only the register and progress ledger

## Failure budget
If the suite fails after 3 focused attempts to get a clean run, stop. Record the failures as `FAIL` and report. Do not edit tests or mark anything `PASS`.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs with their recorded status, (4) new dependencies (none), (5) assumptions, (6) open questions and defects, (7) human review focus: the reviewer column, gaps marked `NOT RUN`. Propose `docs(test): record test evidence` and a PR description.

## Stop and ask if
A case has no test; the suite needs credentials or a live provider; a result looks implausible (re-run first); someone asks you to mark a case `PASS` without a run.
