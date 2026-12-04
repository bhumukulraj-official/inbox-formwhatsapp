# 56 — Accessibility and responsive checks · Form2WhatsApp

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `38-ui-states-and-a11y.md`, `52-e2e-acceptance.md`
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline), `docs/product/PILOT_SPEC.md` §2, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S12), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the axe tests added in `38`
**Gate:** none
**Human inputs needed:** a human completes one manual screen-reader or keyboard spot check and signs the record (the agent cannot sign)
**Produces:** an accessibility evidence section appended to `docs/engineering/TEST_EVIDENCE.md` (create the file if `55` has not), plus any new axe or keyboard tests. Protected files: none.

## Role
You are a senior engineer verifying Form2WhatsApp's screens against WCAG 2.2 AA with tools and a manual keyboard pass, and recording real results.

## Context
- Key screens: operator login, form builder, publish controls, hosted public form (including the unchecked consent checkbox), submission list and detail, delivery list and detail with retry, error and empty states.
- WCAG items that matter here: label and error association, consent checkbox label with full text, 24×24 px targets, focus visible and not hidden, reflow at 320 px and 200% zoom, contrast 4.5:1 and 3:1, live-region status messages, no drag-only reorder.
- Delivery status text plus icon (no colour alone).
- The respondent audience uses low-end phones; mobile reflow of the public form is the priority.
- Case ID: FW-A11Y-01. Related visible states: FW-F1-F, FW-F2-F, FW-F3-F, FW-F4-F.
- Results go in the evidence register with command and numbers.

## Task
1. Run axe-core against every key screen in the states: empty, filled, error, loading and success; record violations per screen.
2. Keyboard-only pass, scripted where possible and manual otherwise: login, build, add a field, reorder with buttons, publish, open the public form, tick consent, submit, review delivery, retry. Record each step, focus order and any trap.
3. Reflow: render at 320 px width and at 200% zoom for the public form and the builder; record two-dimensional scroll findings.
4. Targets: assert interactive elements are at least 24×24 CSS px via a script on the key screens.
5. Contrast: record automated results and flag borderline pairs for a human.
6. Fix only trivial CSS or label defects here if the prompt of the owning slice allows it; otherwise list defects for `90-bugfix.md`. Do not weaken any rule.

## Process
1. **Explore (read-only):** list screens and states, read the `38` axe tests and run them.
2. **Plan:** at most 6 bullets (screens, tools, evidence format).
3. **Tests first:** add any missing failing axe or target-size test before a fix; show the failure.
4. **Implement:** minimal fixes only if listed in item 6; otherwise report.
5. **Verify:** format, lint, typecheck, tests, audit; re-run axe.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: evidence with commands and numbers, no soft claims like "accessible".
- Standards for this stage: `02-STANDARDS.md §S4` (all bullets and the verification line), `§S12` (public-form web vitals recorded in `57`, not here).
- **Anti-cheating:** no disabling axe rules, no hard-coded passing results, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no deleted tests or reduced assertion counts. Readable failures.
- Do not build: new design systems, overlays or "accessibility widgets", analytics.
- No new dependencies beyond the a11y tool already approved in `_state/PLAN.md`.
- Never edit or delete an existing test.
- Do not claim conformance or certification; record findings and pass or fail per check.
- Do not change protected files.
- Use synthetic data only.

## Acceptance (done means)
- [ ] axe results recorded per screen and state, with the command and date
- [ ] Keyboard-only pass recorded step by step with outcome
- [ ] 320 px and 200% zoom recorded for the public form and builder
- [ ] Target-size assertion passes or defects are listed
- [ ] Contrast results recorded, borderline pairs flagged
- [ ] FW-A11Y-01 status updated in `_state/PROGRESS.md` with evidence location
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S4 verification complete
- [ ] A human signed or was asked to sign the manual spot check

## Failure budget
If a violation persists after 3 focused attempts, stop. Record rule, element and hypothesis. Do not disable the rule.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions and defects, (7) human review focus: manual pass notes and borderline contrast pairs. Propose `test(a11y): record accessibility evidence` and a PR description.

## Stop and ask if
A fix would change consent wording or layout meaning; a defect needs a design decision; the manual pass cannot be done in the session; the tool cannot run in the sandbox.
