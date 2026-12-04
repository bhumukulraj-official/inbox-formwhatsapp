# 57 — Performance smoke · Form2WhatsApp

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `35-background-work.md`, `38-ui-states-and-a11y.md`, `51-integration-tests.md`
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline: one business, one form, the approved quota; no SLA sold), `docs/operations/DEPLOYMENT.md` (Monitoring and cost control), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S12, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the `35` worker tests for how to run the app with a fake provider
**Gate:** FW-05 (approved quota and rate limits size the load test), FW-09 (representative synthetic fixtures)
**Human inputs needed:** approved quota and rate limits
**Produces:** a load-smoke script, query-plan notes and web-vitals results appended to `docs/engineering/TEST_EVIDENCE.md` (create if missing), possible index additions through a new migration only if a plan shows a real need. Protected files: new migrations only.

## Role
You are a senior engineer sizing Form2WhatsApp's performance checks to one business, one form and the approved quota, and recording honest numbers.

## Context
- No availability, response-time or recovery SLA is sold (`docs/product/PRD.md`). Targets in `02-STANDARDS.md §S12` are working targets: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a throttled mid-range mobile profile; submission API p95 under 500 ms on staging-like data.
- Hot queries: quota count per form, submission list by `(formId, createdAt)`, due-delivery claim by `(status, nextAttemptAt)`, idempotency key lookup, provider event lookup.
- Public endpoints have rate limits and quota (`22`); load beyond the quota is rejected by design, not a failure.
- The worker polls PostgreSQL; backlog behaviour after an outage matters (`35`).
- Case ID: FW-PERF-01. Build for pilot scale only; do not engineer for scale the docs exclude.

## Task
1. Seed synthetic data at 2× the approved quota and run `EXPLAIN (ANALYZE)` for each hot query; record plan, rows and time; confirm indexes are used and no N+1 exists in list handlers (count queries per request).
2. Write a small load smoke script (using a tool named in the plan, or a script with the language runtime's HTTP client) that: submits at the approved rate for a short window against the fake provider, confirms accepted submissions equal delivered messages, confirms rate limit and quota rejections return 429 or the approved status, and records p50 and p95 latency.
3. Measure web vitals for the hosted public form and the builder on a throttled mobile profile; record LCP, INP (or the closest lab metric), CLS and transferred bytes.
4. Backlog drain: with the fake provider down, queue deliveries up to the quota, bring it back, record time to drain and confirm no duplicate message.
5. Report findings; add an index by new migration only if a plan proves a need and the owner agrees.

## Process
1. **Explore (read-only):** read quota, rate-limit and worker code, run the app with the fake provider.
2. **Plan:** at most 6 bullets (data size, tools, metrics, risks).
3. **Tests first:** add a failing assertion test for any threshold you intend to enforce (for example query count per list request); show it fail first.
4. **Implement:** scripts and notes only; production changes need a recorded finding first.
5. **Verify:** format, lint, typecheck, tests, audit; re-run the smoke twice.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: numbers with commands, no adjectives like "fast".
- Standards for this stage: `02-STANDARDS.md §S12` (targets, EXPLAIN, load sized to the pilot), `§S6` (indexes on foreign keys and hot lookups, pagination hard limits), `§S5` (backoff behaviour during backlog).
- **Anti-cheating:** no hard-coded passing numbers, no `skip`/`only`/`xfail`, no mocking the database in query-plan checks, no swallowed exceptions, no deleted tests or reduced assertion counts.
- Do not build: caching layers, CDN configuration, queue services, autoscaling, anything for traffic beyond the quota, a monitoring stack.
- No new dependencies unless `_state/PLAN.md` names a load tool.
- Never edit or delete an existing test.
- Run load only against local or staging with the fake provider; never against the live provider or production.
- Do not change protected files except by a new migration with owner approval.
- Synthetic data only; fake phone numbers.

## Acceptance (done means)
- [ ] `EXPLAIN` results recorded for all hot queries, indexes confirmed used or findings listed
- [ ] Query counts per list request recorded; no N+1
- [ ] Load smoke at the approved rate: accepted equals delivered, rejections match the policy, p50 and p95 recorded
- [ ] Web vitals recorded on the throttled mobile profile, with the profile described
- [ ] Backlog drain recorded with no duplicate message
- [ ] FW-PERF-01 status updated in `_state/PROGRESS.md`
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S12 targets compared with results, no SLA claim made
- [ ] Diff contains only this stage's work

## Failure budget
If a target is missed and a fix does not work after 3 focused attempts, stop. Record the numbers, the plan and your hypothesis. Do not tune the test or change the threshold.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results (numbers), (3) case IDs covered, (4) new dependencies, (5) assumptions about the approved quota, (6) open questions and findings, (7) human review focus: any new index migration. Propose `test(perf): add performance smoke and evidence` and a PR description.

## Stop and ask if
FW-05 quota is unapproved; a result suggests the design cannot meet the quota (scope question); load against a non-fake provider is requested; an index migration is needed.
