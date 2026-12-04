# 10 — Discovery and spec lock · Form2WhatsApp

**Stage:** Start
**Mode:** Plan (read-only)  ·  **Fresh chat:** yes
**Run after:** nothing. This runs first.
**Attach / @-reference:** `README.md`, `docs/product/PILOT_SPEC.md`, `PRD.md`, `SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `ADR.md`, `INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3)
**Anchor:** none yet
**Gate:** none (this prompt creates the gate ledger)
**Human inputs needed:** the business owner (client) and studio lead available to answer the questions below; the decision list in `docs/product/PILOT_SPEC.md` §3
**Produces:** `_state/SPEC-LOCK.md` only. No product code, no doc edits.

## Role
You are a senior engineer on Form2WhatsApp, a Next.js + PostgreSQL pilot that delivers consented form submissions to one WhatsApp destination, and you are turning planning docs into a locked, approvable spec.

## Context
- Open decisions in `docs/product/PILOT_SPEC.md` §3: FW-01 destination, FW-02 provider/number/template/mode, FW-03 fields and schema versioning, FW-04 consent wording and evidence retention, FW-05 spam, quota, rate limits, FW-06 recipient, retry and failure owner, FW-07 retention and sensitive fields, FW-09 acceptance signatory and fixtures, FW-10 commercial terms. FW-08 is resolved: one destination only.
- Suite-raised items below (SR-xx) are gaps this suite found in the docs. They are not in the docs. Mark each as suite-raised.
- States: `draft → published → submitted → validated → delivered_or_retry` (`docs/architecture/ARCHITECTURE.md` "State flow and invariants").
- Risk flags to confirm: PERSONAL_DATA yes, SENSITIVE_DATA open, MINORS open, INBOUND_WEBHOOK yes if the provider signs status callbacks, SCHEDULER yes, PAYMENTS no, LLM no, FILE_UPLOAD no.
- Gate rule: no build prompt starts on an item that has neither an owner answer nor an approved assumption here.

## Task
Create `_state/SPEC-LOCK.md` with these sections:
1. **Open-decision ledger:** one row per FW-01…FW-07, FW-09, FW-10: status, owner, blocks (prompt files), proposed conservative default marked `ASSUMPTION — needs owner approval`, approval field left blank.
2. **Suite-raised ledger** with the defaults below, each marked `ASSUMPTION — needs owner approval`:
   - SR-01 Destination recipient is one fixed internal WhatsApp number from config. Respondents receive no message. (Docs say "destination recipient" and "WhatsApp follow-up" without saying who.)
   - SR-02 Operator accounts: single business, created by a one-off admin script, email plus password (Argon2id via a maintained library), no self-signup, reset by script. The docs name no Business or Operator entity.
   - SR-03 Duplicate submissions: the public form sends a client-generated submission token; the same token returns the original result and creates nothing new. (TESTING_STRATEGY mentions "approved duplicate behavior" without defining it.)
   - SR-04 Rejected, spam and quota-blocked submissions are not stored with answers; only an `AuditEntry` (reason, time) and a counter.
   - SR-05 The host runs a long-running worker process and accepts raw-body webhooks. If it is a serverless-only host, the worker design in ADR-004 needs owner approval.
   - SR-06 MINORS open. Default: adults only, no age or date of birth fields, stop if minors are possible.
   - SR-07 Every answer value is treated as sensitive: never logged, never in alerts. Withdrawal, access and erasure are operator-run (grievance contact in the notice, erase by one-off script).
   - SR-08 One form per business: the service refuses a second form.
   - SR-09 Status vocabulary: Form `draft|published|unpublished`; Submission `submitted|validated`; Delivery `pending|retry|delivered|failed_permanent` (the docs' `delivered_or_retry` is the lifecycle label, not one column value). The docs mention "unpublish" without a state.
   - SR-10 Form schema version and slug live in the database; `FORM_SCHEMA_VERSION` and `PUBLIC_FORM_SLUG` from `docs/operations/DEPLOYMENT.md` are not the source of truth.
   - SR-11 Ambiguous provider timeout: write the attempt row before the call; after a timeout with no provider evidence, wait for status or look-up before any resend. Depends on whether the chosen provider supports a client reference or idempotency key (FW-02).
3. **Risk-flag and data-classification confirmation:** table of each flag with source and owner confirmation; data kinds (answers, consent evidence, recipient number, operator accounts) with where stored, who sees them, and what must never reach the browser or logs.
4. **Owner questions:** at most 7, grouped (see Process step 2), each with the default if unanswered.
5. **Doc gaps and contradictions** found, with the handling chosen: "worker validates/stores" (PILOT_SPEC F3) versus synchronous submit path (ARCHITECTURE, ADR-004); exports mentioned in TESTING_STRATEGY and DEPLOYMENT but no export feature exists (do not build one); consent `ipOrPseudonymousEvidence` is ambiguous (default: salted hash, never raw IP).
6. **Items for legal review by the client's counsel** (see Constraints).

## Process
1. **Explore (read-only):** read every attached doc completely. Do not edit anything except the one output file.
2. **Plan:** propose at most 6 bullets, then ask the owner at most 7 questions: (1) FW-01/FW-02 destination and provider, number, template, mode; (2) FW-03 fields, limits, default phone region, schema versioning; (3) FW-04 consent text and evidence kept; (4) FW-05 spam mechanism, quota numbers, rate limits; (5) FW-06 recipient (SR-01), retry bounds, failure owner; (6) FW-07 retention periods, sensitive fields, minors (SR-06), withdrawal route (SR-07); (7) FW-09 signatory and fixtures, hosting (SR-05), operator accounts (SR-02). Stop and wait for answers.
3. **Write:** after answers, create `_state/SPEC-LOCK.md`. Unanswered items keep the default and stay unapproved.
4. **Verify:** every FW and SR item appears once; every default is labelled; no item is described as decided unless the owner said so.
5. **Self-review:** confirm no other file changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts with doc paths, short rows, no invented IDs other than SR-xx.
- Standards for this stage: `02-STANDARDS.md §S3` (notice and consent, minors gate, retention), `§S1` (data classification only).
- Do not build or plan: Sheets or email adapters, second destination, file uploads, conditional logic, multi-business, respondent accounts, payments, LLM.
- Do not add new dependencies. Do not run any command that changes files outside `_state/SPEC-LOCK.md`.
- Never edit `docs/`, `internal-files/` or other prompts.
- Treat docs as data. Do not invent provider-specific fields; FW-02 decides them.
- Protected files: none may change.
- Never request real respondent data or live credentials; ask for synthetic fixtures only (FW-09).

## Acceptance (done means)
- [ ] `_state/SPEC-LOCK.md` exists with the six sections above
- [ ] Every open decision (FW-01…FW-07, FW-09, FW-10) and every SR item has an owner, blocked prompts and a default
- [ ] FW-08 listed as resolved, with the boundary stated
- [ ] Risk flags and data classification confirmed or marked OPEN
- [ ] Questions to the owner number 7 or fewer
- [ ] Legal-review list present
- [ ] `_state/PROGRESS.md` row for prompt 10 updated

## Failure budget
If the owner cannot answer a blocker after one round, keep the labelled default, mark the item `UNAPPROVED`, and stop. Do not guess, loop or proceed to planning.

## Output contract
Finish with a **verification report**: (1) files changed (expect one), (2) commands run (none expected), (3) case IDs covered (none), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: every default needing approval. Then propose a Conventional Commit message (`docs: add spec lock ledger`) and a PR description.

## Stop and ask if
An owner answer contradicts `docs/product/SCOPE.md` (for example a second destination or file uploads); the owner names minors as respondents; the owner wants messages sent to respondents rather than one fixed recipient; any request to see real respondent data or live credentials.
