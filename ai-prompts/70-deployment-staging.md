# 70 — Deployment to staging · Form2WhatsApp

**Stage:** Ship
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `50`–`57`, `60`–`63` complete; `_state/PROGRESS.md` shows the build and test prompts DONE
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (all sections), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S1), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none
**Gate:** FW-01, FW-02 (sandbox provider only), FW-05, FW-07, SR-05 (host runs a worker and raw-body webhooks)
**Human inputs needed (human-only):** the staging host account and HTTPS URL; a staging PostgreSQL; WhatsApp provider **sandbox or test** credentials and a test recipient, entered by the human into the host's secret store (never pasted into chat); the client's approval to use the sandbox
**Produces:** deployment scripts or config for staging, a staging smoke checklist record, rollback step text in the README or `docs/operations/` addition (new file), `_state/PROGRESS.md` update. Protected files: deploy config, `Dockerfile`/compose if used.

## Role
You are a senior engineer deploying Form2WhatsApp's web app, worker and database migrations to staging and proving the flows with a sandbox provider.

## Context
- Runtime: one Next.js app, one delivery worker, PostgreSQL (`docs/operations/DEPLOYMENT.md`). Proposed sequence: `npm ci`, tests, `npm run build`; back up then apply the controlled migration; start the app and the worker; configure the sandbox status webhook with signature verification; run F1–F4 smoke and failure cases; verify one consented submission end to end; replay the same key and confirm no duplicate message; confirm answers are absent from logs.
- Environments are separate: synthetic development, staging, production, each with its own forms, database, WhatsApp sender and recipient.
- Provider mode must be labelled `sandbox` in all evidence. Live only after the client's approval; this stage never touches live.
- Smoke failure cases: invalid schema, missing consent, spam or quota rejection, denied template, failed delivery.
- Keep the previous release for rollback; schema rollback may need a forward fix or restore (`DEPLOYMENT.md`).
- Cases here: FW-SEC-04 (staging smoke part), plus runs of FW-F1-P to FW-F4-P on staging.

## Task
1. Write the deploy procedure as scripts or host configuration: build, migrate (separate ordered step, backup first), start web and worker as separate processes, graceful shutdown, readiness check before traffic.
2. Document the rollback step: previous release restore, migration compatibility rule (expand then contract), and when to restore from backup instead.
3. Provide a staging smoke checklist: health endpoints, operator login, build and publish a form, submit with and without consent, quota and rate-limit rejection, one delivery with the sandbox provider showing provider ID and status, replay of the same key with no duplicate, webhook signature rejection of a forged call, log grep for answers and tokens.
4. Run the checklist with the human supplying the staging credentials; record results in `docs/engineering/TEST_EVIDENCE.md` with environment `staging` and provider mode `sandbox`.
5. List anything the human must do next (DNS, TLS, production account, provider live approval).

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, the env schema, scripts and the worker. Confirm host capability (SR-05).
2. **Plan:** at most 6 bullets (steps, secrets handling, rollback). Ask for the human inputs and stop.
3. **Tests first:** write the smoke checklist as an executable script where possible and show it failing against an unstarted target.
4. **Implement:** the smallest deploy configuration that works; no production steps.
5. **Verify:** run the checklist on staging; verify rollback on staging once.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain scripts, no orchestration frameworks, comments only for why.
- Standards for this stage: `02-STANDARDS.md §S5` (twelve-factor config, health, migration step, rollback, timeouts, graceful shutdown), `§S1` (HTTPS only, headers present, no secrets in logs or bundle, webhook signature).
- **Agent may:** staging deploys and documentation. **Only a human may:** production credentials, client sign-off, DNS, provider live approval, WhatsApp account recovery.
- Do not build: production deployment, infrastructure-as-code for several clouds, monitoring stacks, anything for a second destination.
- No new dependencies.
- Never edit or delete tests. Never print secrets or paste them into files.
- Protected files this stage may change: deploy config and `Dockerfile`/compose if used, flagged for human review.
- Staging uses synthetic respondents and the sandbox recipient only.

## Acceptance (done means)
- [ ] Staging runs web and worker over HTTPS; readiness passes
- [ ] Migration applied by a separate step after a backup; rollback step written and exercised once
- [ ] Smoke checklist run and recorded: FW-F1-P to FW-F4-P and the failure cases listed, labelled `staging` and `sandbox`
- [ ] Replay of the same key produced one provider message
- [ ] Forged webhook rejected; logs contain no answers, recipient or tokens
- [ ] FW-SEC-04 staging smoke part recorded (restore part belongs to `71`)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only deploy work; no secrets committed
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If a step fails after 3 focused attempts, stop. Report the step, output (redacted) and hypothesis. Do not disable checks or point at production.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: deploy config, secret handling, rollback text. Propose `ci: add staging deployment procedure` and a PR description.

## Stop and ask if
The host cannot run a worker or raw-body webhooks (SR-05); the provider has no sandbox (FW-02); a secret would need to be written to a file; any step would use production or live credentials; the client has not approved sandbox use.
