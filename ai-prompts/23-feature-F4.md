# 23 — Feature F4: deliver to one destination (domain and operator view) · Form2WhatsApp

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md`; validated submissions create pending `Delivery` rows
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 "F4 — Deliver to the one named WhatsApp destination" and "State and action rules", `docs/engineering/TESTING_STRATEGY.md` (FW-F4-P / FW-F4-F, FW-ST-02, FW-ST-03), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/architecture/ADR.md` ADR-004, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S5, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1–F3 files listed in `_state/PLAN.md`
**Gate:** FW-01 (WhatsApp destination), FW-02 (provider, template, mode), FW-06 (recipient, retry bounds, failure owner), SR-01, SR-09, SR-11
**Human inputs needed:** approved retry bounds and the named failure owner (FW-06); provider name for adapter-port shape (FW-02)
**Produces:** delivery domain module, adapter port with an in-memory fake, delivery service, operator delivery list and manual retry, tests. The real adapter is `30`; the worker loop is `35`. Protected files: none.

## Role
You are a senior engineer on Form2WhatsApp building delivery logic against an adapter port so the provider can be added behind it later.

## Context
- Actor: worker delivers; operator reviews and retries. Input: validated submission, approved template and version, configured recipient, provider credentials. Output: `Delivery(providerMessageId, status, attempts, nextAttemptAt, sanitizedError)`.
- Validation: only the configured destination is allowed; template and recipient must be approved; idempotency key is submission + destination + template version.
- Empty state: no validated submissions means no delivery action. Error state: denied template, invalid recipient, timeout or rate limit, or quota exhaustion leaves a retry state with visible evidence; no false delivered status.
- Permission failure: respondent cannot trigger or read delivery; worker cannot change destination; cross-business denied.
- Statuses per SR-09: `pending`, `retry`, `delivered`, `failed_permanent`. Transient failure stays retryable with bounded exponential backoff and jitter; permanent failure needs operator review. Delivered requires provider evidence (a provider message ID or confirmed status).
- Manual retry reuses the same idempotency key and is allowed only from `retry` or `failed_permanent`. Competing mutations use the version guard (409).
- SR-11: write the attempt record before the provider call; ambiguous timeout waits for evidence before any resend.
- Audit entry on manual retry and destination config change (`FW-AU-01`).

## Task
Implement F4 domain and operator side:
1. Pure delivery state machine `transition(status, event)` for every legal transition and a rejection for every illegal one.
2. Pure `classifyFailure` mapping a normalised provider error (denied template, invalid recipient, timeout, rate limit, quota) to `retry` or `failed_permanent` with a sanitized code (`FW-WH-03` mapping part).
3. Pure `nextAttemptAt(attempts, now, config)` bounded exponential backoff with jitter from the injected random source; stops at `DELIVERY_MAX_ATTEMPTS` (then `failed_permanent`).
4. `DestinationAdapter` port: `send(message, idempotencyKey)` returns `{ outcome: accepted | transient | permanent | unknown, providerMessageId?, code? }`. Provide an in-memory fake that dedupes by key. The message content builder uses only approved fields (FW-07), never field values outside the approved list.
5. `deliverOne(deliveryId)` service: claim, record attempt, call the port, apply the state machine, persist, audit. Never sets `delivered` without evidence from the port.
6. Operator delivery list and detail (status as text, attempts, sanitized error, provider ID) and a manual retry action scoped by `businessId`. Destination is read from validated configuration and cannot be changed by worker or respondent.

## Process
1. **Explore (read-only):** read attached docs and anchors. Find how F3 creates the pending delivery row.
2. **Plan:** at most 6 bullets. Stop and ask if FW-02 or FW-06 are unapproved.
3. **Tests first:** `FW-F4-P marks delivered only when the port returns provider evidence`; `FW-F4-F leaves a visible retry state for denied template, invalid recipient, timeout, rate limit and quota`; `FW-F4-F never reports delivered without evidence`; `FW-F4-F manual retry does not create a second message`; `FW-F4-F worker context cannot change the destination`; `FW-F4-F respondent and other business cannot read or retry`; every legal and illegal transition; backoff bounds and cap; unknown outcome does not resend immediately. Show failures.
4. **Implement:** domain first, then service, then UI.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit, axe on delivery screens.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: imitate F1–F3, pure state machine and classifier, no provider names in domain code.
- Standards for this stage: `02-STANDARDS.md §S1` (scope by business, no recipient or answers in logs, deny worker config changes), `§S5` (backoff with jitter and cap, timeouts, no false success), `§S6` (idempotency key, 409 version guard), `§S4` (status as text plus icon, retry button with live-region message).
- Do not build: a second destination, Sheets or email adapters, fan-out, delivery to respondents, templates editor, bulk or marketing sends, inbound bot, delivery analytics.
- No new dependency unless `_state/PLAN.md` names it.
- Never weaken or delete existing tests.
- No real provider calls in this stage; the fake only.
- Do not change protected files.

## Acceptance (done means)
- [ ] State machine and classifier unit tests cover every legal and illegal transition (supports FW-ST-01)
- [ ] FW-F4-P and FW-F4-F covered at unit level with the fake; integration level on real PostgreSQL for the service
- [ ] Manual retry reuses the same key and produces one logical message in the fake
- [ ] FW-AU-01 (manual retry): audit entry written
- [ ] Operator list and detail scoped; respondent and cross-business denied
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S1 denial tests, S5 backoff and cap test, S4 axe run
- [ ] Diff contains only F4 domain and operator work
- [ ] `_state/PROGRESS.md` updated; real-adapter and worker parts noted as owned by `30` and `35`

## Failure budget
If the same check fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: state machine, failure classifier, evidence rule for `delivered`. Propose `feat(delivery): add delivery state machine and operator retry` and a PR description.

## Stop and ask if
FW-01 or FW-02 is open; FW-06 bounds are missing; SR-01 changes to messaging respondents; the owner asks for a second destination; any step would call a real provider.
