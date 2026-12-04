# 38 — UI states and accessibility · Form2WhatsApp

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23`, `30`, `35`; builder, hosted form, submission list and delivery screens exist
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline), `docs/product/PILOT_SPEC.md` §2 (empty and error states per feature), `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S12), `_state/PLAN.md`
**Anchor:** the F1 builder page and the F2 hosted form page
**Gate:** FW-04 (consent text length affects layout), FW-03 (field count limit)
**Human inputs needed:** none
**Produces:** UI state components, copy for states, a11y fixes, axe test runs in the test suite. Protected files: none.

## Role
You are a senior frontend engineer making every Form2WhatsApp screen usable on a low-end Android phone and with a keyboard alone.

## Context
- Screens: operator login, form builder, publish controls, hosted public form, submission list and detail, delivery list and detail with retry.
- Required states from `PILOT_SPEC.md`: F1 empty form and field-level errors; F2 draft shows no public page, publish failure retryable; F3 empty submission list with the published link, field errors that keep safe values; F4 no validated submissions means no delivery action, retry state with visible evidence.
- Delivery status shown as text plus icon ("Delivered", "Retrying", "Needs review", "Pending"), never colour only.
- Respondents are anyone with a phone: low-end Android, slow network; the public form is the heaviest-used screen.
- PRD: UI must expose empty, loading and error states, keyboard-accessible controls and mobile-readable form screens.
- Case IDs: FW-A11Y-01 (build side), supports FW-F1-F, FW-F2-F, FW-F3-F, FW-F4-F visible states.

## Task
1. Audit each screen for loading, empty, error and permission-denied states; add the missing ones with short plain copy.
2. Fix labelling: every input has a label; the consent checkbox label contains the full consent text; errors are text tied to the field with `aria-describedby`; status messages use a live region.
3. Keyboard: logical order, visible focus, no focus trap, builder field reorder via buttons.
4. Layout: 320 px width and 200% zoom reflow without two-dimensional scroll; targets at least 24×24 CSS px; `prefers-reduced-motion` respected.
5. Public form weight: no third-party scripts, no web fonts beyond what the plan allows, no layout shift from late-loading elements, inputs use `type="tel"`, `type="email"` and sensible `autocomplete`.
6. Add automated axe checks for each key screen to the test suite; keyboard-path tests for builder, publish, submit and retry.

## Process
1. **Explore (read-only):** run the app, list every screen and state, read the anchor pages. Note missing states.
2. **Plan:** at most 6 bullets (screens, states to add, fixes, tests).
3. **Tests first:** add failing component or page tests for each missing state and an axe test per screen; show failures that point at real violations.
4. **Implement:** smallest fix per violation; reuse the anchor's components.
5. **Verify:** format, lint, typecheck, tests, audit; re-run axe; keyboard pass.
6. **Self-review the diff:** remove any UI kit or style system added without need; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML first, ARIA only where HTML cannot express it, short domain copy, no decorative animation.
- Standards for this stage: `02-STANDARDS.md §S4` (all bullets: keyboard, contrast, labels, errors, 24 px targets, reflow, reduced motion, mobile-first), `§S12` (public form bundle size, CLS ≤ 0.1), `§S3` (consent notice remains standalone and unchanged by styling).
- Do not build: a design system, dark mode, i18n framework, animations, analytics, a public status page, an operator dashboard with charts.
- No new dependency except an a11y test tool named in `_state/PLAN.md` (axe-core). Verify before install.
- Never weaken or delete existing tests. Never silence an axe rule without a written reason and human sign-off.
- Do not display answer values in list views beyond what `22` shows; do not add tooltips with answers.
- Do not change protected files.

## Acceptance (done means)
- [ ] Every screen has loading, empty, error and denied states where applicable, each tested
- [ ] axe-core run passes on every key screen (record the command and result)
- [ ] Keyboard-only path works for builder, publish, submit and retry
- [ ] 320 px and 200% zoom reflow check recorded
- [ ] Delivery status never relies on colour alone
- [ ] Public form loads no third-party scripts
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S4 items listed above pass
- [ ] Diff contains only UI-state and a11y work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If a violation persists after 3 focused attempts, stop. Report the rule, the element and your hypothesis. Do not disable the rule.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results (axe output summarised), (3) case IDs covered, (4) new dependencies (a11y tool only, if any), (5) assumptions, (6) open questions, (7) human review focus: consent checkbox markup, live regions, focus handling. Propose `feat(ui): add states and accessibility fixes` and a PR description.

## Stop and ask if
A fix needs a UI library; consent text cannot fit without altering its wording (owner decision); a state needs data the operator should not see; a design change would hide the consent notice.
