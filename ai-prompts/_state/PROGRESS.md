# PROGRESS — Form2WhatsApp

Ledger updated by build agents at the end of every stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE (<commit>)`, `BLOCKED (<reason>)`. Case statuses: `NOT RUN`, `PASS (<test file>, <date>)`, `FAIL`. Never mark a case `PASS` without a recorded run. Companion files in this folder: `SPEC-LOCK.md` (created by prompt 10), `PLAN.md` (created by prompt 11).

## Prompts

| Prompt | Stage | Status |
|---|---|---|
| 10-discovery-spec-lock.md | Start | NOT STARTED |
| 11-plan.md | Start | NOT STARTED |
| 12-scaffold.md | Start | NOT STARTED |
| 13-ci-guardrails.md | Start | NOT STARTED |
| 14-data-model.md | Start | NOT STARTED |
| 15-auth-permissions.md | Start | NOT STARTED |
| 16-cross-cutting-foundations.md | Start | NOT STARTED |
| 20-feature-F1.md | Build | NOT STARTED |
| 21-feature-F2.md | Build | NOT STARTED |
| 22-feature-F3.md | Build | NOT STARTED |
| 23-feature-F4.md | Build | NOT STARTED |
| 30-integration-whatsapp.md | Build | NOT STARTED |
| 35-background-work.md | Build | NOT STARTED |
| 38-ui-states-and-a11y.md | Build | NOT STARTED |
| 39-privacy-consent-retention.md | Build | NOT STARTED |
| 50-unit-test-gap-pass.md | Test | NOT STARTED |
| 51-integration-tests.md | Test | NOT STARTED |
| 52-e2e-acceptance.md | Test | NOT STARTED |
| 53-negative-security-privacy-tests.md | Test | NOT STARTED |
| 54-concurrency-idempotency-resilience.md | Test | NOT STARTED |
| 55-test-evidence-register.md | Test | NOT STARTED |
| 56-accessibility-and-responsive-checks.md | Test | NOT STARTED |
| 57-performance-smoke.md | Test | NOT STARTED |
| 60-self-review-and-human-pass.md | Review | NOT STARTED |
| 61-security-review.md | Review | NOT STARTED |
| 62-independent-review.md | Review | NOT STARTED |
| 63-supply-chain-and-license-audit.md | Review | NOT STARTED |
| 70-deployment-staging.md | Ship | NOT STARTED |
| 71-backup-restore-runbook.md | Ship | NOT STARTED |
| 72-handover-docs.md | Ship | NOT STARTED |
| 73-release-gate-audit.md | Ship | NOT STARTED |
| 90-bugfix.md | Utility | NOT STARTED (on demand) |
| 91-change-request.md | Utility | NOT STARTED (on demand) |
| 92-resume-context.md | Utility | NOT STARTED (on demand) |
| 93-dependency-update.md | Utility | NOT STARTED (on demand) |

## Acceptance cases

IDs `FW-F1-P` … `FW-F4-F` come from `docs/engineering/TESTING_STRATEGY.md` (feature table). `FW-ST-*` and `FW-SEC-*` are the unnumbered "State, provider and idempotency checks" and "Security and operational checks" in that file, numbered here in the order the file lists them. `FW-WH-*`, `FW-AU-01`, `FW-PV-01`, `FW-A11Y-01`, `FW-PERF-01` are added by this suite from `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/product/PRD.md` and `02-STANDARDS.md`. Levels: U unit, I integration, E e2e, S staging or manual evidence.

| Case ID | Condition (short) | Owning prompt(s) | Level | Status |
|---|---|---|---|---|
| FW-F1-P | Valid fields, required flags, consent text save as versioned draft | 20, 52 | U+I, E | NOT RUN |
| FW-F1-F | Duplicate keys, missing select options, bad phone/email rule, over-limit rejected; respondent/worker/cross-business denied | 20, 53 | U+I | NOT RUN |
| FW-F2-P | Valid schema publishes to slug with unchecked required consent and recorded version | 21, 52 | U+I, E | NOT RUN |
| FW-F2-F | Invalid schema cannot publish; failed publish keeps live version; drafts not public; only operator publishes | 21, 53 | U+I | NOT RUN |
| FW-F3-P | Consented valid submission stored once with schema version and consent evidence; operator reads it | 22, 52 | U+I, E | NOT RUN |
| FW-F3-F | Missing consent, invalid fields, spam, quota create nothing deliverable; respondent cannot list; no answers in logs | 22, 53 | U+I | NOT RUN |
| FW-F4-P | Worker sends approved template to configured recipient; provider ID and status stored | 23, 30, 35, 52 | U, I, E | NOT RUN |
| FW-F4-F | Denied template, invalid recipient, timeout, rate limit, quota give visible retry, no false delivered, no duplicate, worker cannot change destination | 23, 30, 35, 52, 54 | U, I, E | NOT RUN |
| FW-ST-01 | Every transition in the state rules incl. rejection, publish versioning, permanent failure | 50 | U (property) | NOT RUN |
| FW-ST-02 | Same payload twice and same delivery job retried: approved duplicate behaviour, one WhatsApp message | 54 | I | NOT RUN |
| FW-ST-03 | Provider timeout after acceptance then retry with same key: one logical delivery | 54 | I | NOT RUN |
| FW-ST-04 | Schema edit after publish leaves live form unchanged; submissions keep their version | 21, 22 | I | NOT RUN |
| FW-SEC-01 | Public views/submits published form only; respondent cannot read submissions, config, delivery status; cross-business denied | 15, 53 | I | NOT RUN |
| FW-SEC-02 | Consent required server-side and retained; logs and exports exclude answers and secrets | 22, 16, 53 | U+I | NOT RUN |
| FW-SEC-03 | Rate limits, spam controls, quotas, input limits (long text, malformed phone/email, HTML/script) | 22, 16, 53 | U+I | NOT RUN |
| FW-SEC-04 | Staging smoke, restore drill, one representative form/submission/delivery, sandbox vs live labelled | 70, 71, 55 | S | NOT RUN |
| FW-WH-01 | Forged or unsigned delivery-status webhook rejected; raw-body signature verified | 30, 53 | U+I | NOT RUN |
| FW-WH-02 | Replayed provider event ID processed once | 30, 54 | I | NOT RUN |
| FW-WH-03 | Denied template, invalid recipient, timeout, rate limit, quota classified as retry or permanent with sanitized error | 30, 35 | U+I | NOT RUN |
| FW-AU-01 | Audit entry for publish, unpublish, edit, destination config, manual retry; no answers or tokens inside | 16, 20, 21, 23 | I | NOT RUN |
| FW-PV-01 | Retention job and erase script remove or anonymise per approved schedule; consent withdrawal stops delivery (gated by FW-07, SR-07) | 39 | I | NOT RUN |
| FW-A11Y-01 | axe-core clean on key screens; keyboard-only pass; 320 px and 200% zoom | 38, 56 | S | NOT RUN |
| FW-PERF-01 | Web vitals, p95, query plans and load smoke at approved quota | 57 | S | NOT RUN |

Total: 23 cases (8 from the docs' feature table, 8 from the docs' unnumbered checks, 7 added by this suite).

## Decisions and deviations

(empty — record each approved assumption, ADR link and deviation here, with date and approver)
