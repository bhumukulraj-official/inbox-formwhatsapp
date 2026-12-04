# 35 — Background work: delivery worker and scheduled jobs · Form2WhatsApp

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `30-integration-whatsapp.md`; `deliverOne`, adapter and webhook exist
**Attach / @-reference:** `docs/architecture/ADR.md` ADR-004, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md` (Failure, Retry), `docs/product/PILOT_SPEC.md` §2 F4, `docs/operations/DEPLOYMENT.md` (Monitoring and cost control, incident runbook), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** `23` delivery service and tests
**Gate:** FW-06 (retry bounds, failure owner), FW-02, FW-07 (retention job schedule, if approved), SR-05 (host runs a long-lived worker), SR-11
**Human inputs needed:** approved `DELIVERY_MAX_ATTEMPTS`, backoff base and cap, approved cost or message cap for the pause rule
**Produces:** worker loop (`npm run worker` or the plan's name), claim logic, backoff scheduling, pause rule, stale-job reporting, hook for the retention job from `39`, graceful shutdown, tests. Protected files: none.

## Role
You are a senior engineer on Form2WhatsApp building the PostgreSQL-backed delivery worker with bounded retries and safe shutdown.

## Context
- ADR-004: persist and validate first, then a PostgreSQL-backed delivery job for the single destination, bounded exponential backoff, idempotency key submission + destination + template version, sanitized errors, operator review of permanent failures. No queue service.
- Statuses: `pending`, `retry`, `delivered`, `failed_permanent` (SR-09). Due work is `Delivery(status in pending, retry and nextAttemptAt <= now)`.
- DEPLOYMENT monitoring: observe failed deliveries and old jobs; pause delivery on repeated permanent failure or budget exhaustion; alerts carry no answers or secrets.
- Incident: after an outage or expired token, queued submissions are preserved and replay idempotently without duplicates.
- Worker cannot change form or destination (`PILOT_SPEC.md` roles).
- Case IDs: FW-F4-P, FW-F4-F (worker part), FW-WH-03 (integration), FW-ST-03 (worker part).
- Worker is a second process from the web app; it shares the same code and database (ADR-001, ADR-004).

## Task
1. Claim loop: select due deliveries with row locking that skips rows locked by another worker, mark `sending` attempt record (SR-11) in the same transaction, release on shutdown.
2. Call `deliverOne` per claimed row; apply backoff from `nextAttemptAt` (pure function from `23`); stop at the max attempts.
3. Pause rule: after N consecutive permanent failures or when the configured cap is hit, stop sending and log a single structured event; resume only by operator action or config change (value from FW-06 and the owner).
4. Ambiguous timeout handling per SR-11: hold the row until a status webhook or a provider look-up gives evidence, then resolve; never blind-resend inside the reconciliation window.
5. Stale-job indicator: count of due rows older than a threshold exposed on the readiness or an operator-only status endpoint, no answers inside.
6. Scheduler hook: a function the retention job from `39` registers into, run at a low frequency and idempotent.
7. Graceful shutdown on SIGTERM: finish or release the current job, then exit.

## Process
1. **Explore (read-only):** read attached docs and the `23` and `30` code. Find the closest existing module to imitate.
2. **Plan:** at most 6 bullets. Ask if SR-05 or FW-06 values are unapproved.
3. **Tests first:** on real PostgreSQL with an injected clock, random source and the adapter fake: two worker instances never process the same delivery (`FW-F4-P`); transient failure schedules the next attempt within bounds and stops at the cap (`FW-F4-F`); permanent failure ends in `failed_permanent` with sanitized error; after an outage, queued rows are delivered once each on replay (`FW-F4-F`, no duplicates); ambiguous timeout is not resent before evidence (`FW-ST-03`); pause rule triggers and stops sending; SIGTERM releases the claimed row; no answers or recipient in any log line. Show failures.
4. **Implement:** smallest change that passes, framework glue thin.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure scheduling functions, thin loop, imitate `23` tests.
- Standards for this stage: `02-STANDARDS.md §S5` (backoff with jitter and cap, timeouts, graceful shutdown, stdout JSON logs, no false success), `§S6` (unique idempotency key, transaction boundaries, index on `Delivery(status, nextAttemptAt)`), `§S1` (no answers, recipient or tokens in logs; worker uses the worker actor only).
- Do not build: Redis, BullMQ or any external queue, cron-as-a-service, a dashboard, alerts to Sheets or email, autoscaling, multi-destination routing.
- No new dependency unless `_state/PLAN.md` names it; stop and ask otherwise.
- Never weaken or delete existing tests. No `sleep`-based waits in tests.
- Do not change protected files.
- Do not run the worker against a live provider or a non-disposable database.

## Acceptance (done means)
- [ ] FW-F4-P and FW-F4-F worker behaviour proven on real PostgreSQL with fakes at the boundary
- [ ] Concurrent workers never double-process a delivery
- [ ] Backoff within bounds, capped at `DELIVERY_MAX_ATTEMPTS`; permanent failures wait for the operator
- [ ] FW-ST-03 worker part: no resend before evidence
- [ ] Pause rule and stale-job indicator tested
- [ ] Graceful shutdown tested
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S5 backoff and shutdown tests, S1 log-redaction test
- [ ] Diff contains only worker work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: claim query and locking, retry caps, pause rule, shutdown path. Propose `feat(worker): add delivery worker with bounded retry` and a PR description.

## Stop and ask if
SR-05 says the host cannot run a long-lived process; FW-06 bounds are missing; a queue service is suggested; a design would resend after an ambiguous timeout without evidence; a live provider or production database is involved.
