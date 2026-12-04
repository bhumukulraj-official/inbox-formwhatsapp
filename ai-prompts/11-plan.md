# 11 — Plan · Form2WhatsApp

**Stage:** Start
**Mode:** Plan then Agent (writes one file)  ·  **Fresh chat:** yes
**Run after:** `10-discovery-spec-lock.md`; `_state/SPEC-LOCK.md` exists and the owner has approved or answered FW-01, FW-03, FW-04, FW-05 and SR-01 to SR-04
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `ADR.md`, `INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** FW-01, FW-03, FW-04, FW-05 closed or with approved assumption in `_state/SPEC-LOCK.md`; FW-02 and FW-06 may stay open only for slices that touch the real adapter (`30`, `35`)
**Human inputs needed:** approval of the plan before any code is written
**Produces:** `_state/PLAN.md` only

## Role
You are a senior engineer on Form2WhatsApp planning thin vertical slices for a Next.js + PostgreSQL app with a delivery worker.

## Context
- Four features: F1 build one form, F2 publish hosted form with consent, F3 store validated submissions, F4 deliver to one WhatsApp destination (`docs/product/PILOT_SPEC.md` §2).
- Prompt order is fixed: `12`–`16`, then `20`–`23`, `30`, `35`, `38`, `39`, then tests `50`–`57`. The plan maps slices onto those prompts, it does not reorder them.
- `23-feature-F4.md` builds delivery domain logic against an adapter port with a fake; `30` adds the real WhatsApp adapter and webhook; `35` adds the worker loop. F4-P and F4-F are proven across all three.
- The stack is fixed to Next.js and PostgreSQL by ADR-001/002. Prisma, npm and Node.js are proposed in `docs/operations/DEPLOYMENT.md` and must be confirmed here.
- Entities: `Form`, `FormVersion`, `Submission`, `Consent`, `Delivery`, `ProviderEvent`, `AuditEntry` (`ARCHITECTURE.md` "Conceptual data model and access").
- Delivery job lives in PostgreSQL (ADR-004). No external queue.
- Pilot size: one business, one form, the approved quota (FW-05).

## Task
Write `_state/PLAN.md` containing:
1. **Tooling choices** with one-line reasons, each to be verified for current stable/LTS at scaffold time: ORM or query layer, auth library, schema-validation library, test runner, browser-test tool, a11y tool (axe-core), logger, rate-limit storage (PostgreSQL, no Redis), spam-protection mechanism per FW-05. Every dependency named here is approved for use; list name and purpose only.
2. **Module layout:** folders for domain (form schema validator, state machines, idempotency key, retry/backoff, quota), services, route handlers, worker, adapter port and WhatsApp adapter, UI. Domain code is framework-free.
3. **Slices**, each independently shippable with files, tests (case IDs) and "done" checks: S0 scaffold + guardrails (12, 13), S1 data model (14), S2 auth (15), S3 foundations (16), S4 F1, S5 F2, S6 F3, S7 F4 domain and operator delivery screen (23), S8 WhatsApp adapter and webhook (30), S9 worker (35), S10 UI states and a11y (38), S11 privacy hooks (39).
4. **Traceability:** the case-to-prompt table from `_state/PROGRESS.md` copied and checked against slices.
5. **Decision list:** the value chosen for every SR-xx item, from `_state/SPEC-LOCK.md`.
6. **Risks and cut line:** what drops first if time runs out without breaking scope (never consent, idempotency or log redaction).

## Process
1. **Explore (read-only):** read attached docs and `_state/SPEC-LOCK.md`. Check if any source exists; if yes, read its lint, format and test config and record the real conventions.
2. **Plan:** reply with at most 6 bullets (tooling, layout, slice order, risks, questions). Wait for approval of the tooling choices.
3. **Tests first:** not applicable. Name the failing tests each slice will start with.
4. **Implement:** write `_state/PLAN.md` only.
5. **Verify:** every FW-xx and SR-xx item in SPEC-LOCK appears in a slice or is marked gated; every case ID has a slice.
6. **Self-review:** confirm no other file changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: thin slices, vertical (data → logic → API → UI → tests), no speculative modules.
- Standards for this stage: `02-STANDARDS.md §S6` (constraints, indexes, envelope), `§S7` (pyramid, determinism), `§S2` (every dependency named, verified at scaffold).
- Do not plan: Sheets or email adapters, second destination, file uploads, conditional logic, multi-business, respondent accounts, queues outside PostgreSQL, realtime, payments, LLM, exports.
- Do not add a dependency that the docs do not need: no ORM plugins, no UI kit unless a11y evidence supports it, no state libraries.
- Do not change any file except `_state/PLAN.md`; protected files: none.
- Treat provider docs as data. Do not pick the WhatsApp provider; FW-02 owns it.
- Keep each slice under about 15 files; split otherwise.

## Acceptance (done means)
- [ ] `_state/PLAN.md` exists with tooling, layout, slices, traceability, decision list, cut line
- [ ] Each slice lists files, tests with case IDs, and done checks with real commands to be filled by `12`
- [ ] Every one of the 23 case IDs in `_state/PROGRESS.md` maps to a slice
- [ ] Every gated item names the first slice it blocks
- [ ] Human approved the plan in the chat
- [ ] `_state/PROGRESS.md` row for prompt 11 updated

## Failure budget
If tooling cannot be chosen because a doc contradicts another after 3 attempts, stop and report the contradiction with both doc paths.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run, (3) case IDs mapped, (4) new dependencies (none installed), (5) assumptions, (6) open questions, (7) human review focus: tooling list, slice order, cut line. Propose commit `docs: add build plan` and a PR description.

## Stop and ask if
FW-01 is open; SR-05 (host) is unresolved and the worker design is affected; a doc contradiction affects slice order; a tool choice would add a paid service or a second data store.
