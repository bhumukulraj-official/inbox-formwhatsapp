# 21 — Feature F2: publish hosted form with consent · Form2WhatsApp

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20-feature-F1.md`; the form service, validator and builder page exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 "F2 — Publish hosted form with consent" and "State and action rules", `docs/engineering/TESTING_STRATEGY.md` (FW-F2-P / FW-F2-F, FW-ST-04), `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3, §S4, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files listed in `_state/PLAN.md` (`20-feature-F1.md` output)
**Gate:** FW-04 (consent wording, evidence retention), FW-03 (schema versioning behaviour), SR-09 (unpublish state)
**Human inputs needed:** client consent wording and notice text (FW-04); grievance contact for the notice (SR-07)
**Produces:** publish and unpublish service, public hosted-form route, consent checkbox, tests. Protected files: none.

## Role
You are a senior engineer on Form2WhatsApp adding publish and the public hosted page, imitating the F1 golden example.

## Context
- Actor: operator publishes and unpublishes; respondent views.
- Input: a valid `FormVersion` and a public slug. Output: a hosted form with a required consent checkbox, **unchecked by default**, and a recorded published schema version.
- Validation: only a valid schema can publish; slug unique and safe (allow-list pattern); consent text required.
- Empty state: an unpublished form shows no public page (404) and the operator sees a clear draft state.
- Error state: a failed publish leaves the prior published version unchanged and shows a retryable error.
- Permission failure: only the operator publishes or unpublishes; public cannot reach drafts or other forms.
- State rules: `draft → published`. Editing a published schema creates a new draft and leaves the live version untouched until republished (`FW-ST-04`).
- Public surface is read-only for the published form; spam and quota must be active before the page is reachable (`docs/product/SCOPE.md` go/no-go).
- Audit entry on publish and unpublish (`FW-AU-01`).

## Task
Implement F2:
1. `publishForm(formId, versionId)` in one transaction: validate with the F1 validator, set `currentPublishedVersionId`, set status, write the audit entry. On any failure roll back so the prior live version is unchanged.
2. `unpublishForm` per the status vocabulary in `_state/SPEC-LOCK.md` (SR-09).
3. A public route `/f/[slug]` (name per plan) that renders only the live published version: title, fields with labels, the consent notice and consent checkbox with full text in its label, a hidden honeypot only if `_state/PLAN.md` approves it. Unknown slug and unpublished form both return 404. The page is read-only; submit wiring comes in `22`.
4. Slug validation helper (lowercase letters, digits, hyphen, length bounds from the plan); unique constraint violations map to a 409.
5. Operator UI: Publish and Unpublish buttons, status badge with text, success and error messages via a live region.

## Process
1. **Explore (read-only):** read attached docs and the F1 anchor files. Imitate their layout, naming and test style.
2. **Plan:** at most 6 bullets. Ask if FW-04 wording or SR-09 is unclear.
3. **Tests first:** `FW-F2-P publishes a valid schema to the slug with an unchecked required consent box and records the version`; `FW-F2-F refuses to publish an invalid schema`; `FW-F2-F keeps the prior live version when publish fails mid-transaction`; `FW-F2-F returns 404 for a draft or unknown slug`; `FW-F2-F denies publish and unpublish for respondent, worker and another business`; `FW-ST-04 editing after publish leaves the live version unchanged until republished`; consent checkbox renders unchecked with no `checked` attribute; script tags in title or consent text render as text. Show failures.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit, axe on the public page.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: imitate the F1 anchor, pure slug and publish-rule functions, thin handlers, no banner comments.
- Standards for this stage: `02-STANDARDS.md §S3` (consent unchecked by default, notice in plain language with data, purpose and grievance contact, text version stored), `§S1` (slug allow-list, rendered text sanitised, draft isolation, deny by default), `§S4` (checkbox label holds full consent text, keyboard operation, 320 px reflow), `§S6` (409 on slug conflict).
- Do not build: custom domains, multiple pages, themes, analytics or tracking scripts, pre-ticked consent, conditional fields, embedding widgets.
- No new dependencies unless `_state/PLAN.md` names them.
- Never weaken or delete existing tests.
- Never invent consent wording: take it from `_state/SPEC-LOCK.md` (FW-04) or use the clearly labelled placeholder from the plan.
- Public route must set no cookies and load no third-party scripts.
- Do not change protected files.

## Acceptance (done means)
- [ ] FW-F2-P: publish records version and shows the unchecked required consent box
- [ ] FW-F2-F: invalid schema, failed publish rollback, draft 404 and permission denials each covered
- [ ] FW-ST-04: edit after publish leaves the live version unchanged
- [ ] FW-AU-01 (publish and unpublish): audit entries written, no answers inside
- [ ] Unit and integration tests named with case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S3 consent default, S1 denial and 404 tests, S4 axe run on the public page
- [ ] Diff contains only F2 work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs now covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: publish transaction, 404 behaviour, consent checkbox markup. Propose `feat(form): publish hosted form with consent checkbox` and a PR description.

## Stop and ask if
FW-04 wording is missing; the owner asks for pre-ticked consent or tracking scripts; a doc contradiction affects the unpublished state; a second form or domain is requested; real respondent data would be needed.
