# 00 — Playbook · Form2WhatsApp (human guide)

Paths are relative to the repo root. `_state/` means `ai-prompts/_state/`. Prompt files live in `ai-prompts/`. Everything a build agent needs is inside this repo: `docs/`, `internal-files/` and `ai-prompts/`.

## 1. The product
- **Form2WhatsApp:** one operator builds one form (text, phone, email, select), publishes it as a hosted page with a required, unchecked consent checkbox, stores validated submissions with schema version and consent evidence, and delivers each one to **one named WhatsApp destination** with provider status, bounded retry and idempotent delivery. Pilot for one business, ₹26,000, bounded scope.
- **Stack:** Next.js full-stack app, PostgreSQL, a separate PostgreSQL-backed delivery worker; Prisma, npm and Node.js are proposed in `docs/operations/DEPLOYMENT.md` and confirmed in `11-plan.md`.
- **Gates:** M1 scope feasibility (destination, provider, template, mode, schema, consent, spam and quota, retention confirmed); M2 reviewable pilot (F1–F4 on staging with failure evidence); M3 handover (acceptance tests, repository, deployment instructions, restore evidence, sanitized delivery records, named signatory). Payments are separate from the gates.

## 2. Run order

Numeric order, with one rule and one swap: **`16` runs before any `20+` feature prompt** (never start a feature without it), and **`55` runs after `56` and `57`** so the register captures their results. Use a fresh chat for every prompt marked "fresh". Commit after every green stage. Save `01-AGENT-RULES.md` as `AGENTS.md` through prompt `12`.

| # | Prompt | Mode | Fresh | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock.md` | Plan, read-only | yes | docs, `01`, `02` | `_state/SPEC-LOCK.md` | Did the owner answer FW-01…FW-07, FW-09, or approve each default? |
| 2 | `11-plan.md` | Plan then Agent | yes | docs, `_state/SPEC-LOCK.md` | `_state/PLAN.md` | **Approve `_state/PLAN.md` (tooling, slices) before running `12`.** |
| 3 | `12-scaffold.md` | Agent | yes | `DEPLOYMENT.md`, plan | app skeleton, `AGENTS.md`, `.env.example` | Are you running in a sandbox or dev container? Versions pinned? |
| 4 | `13-ci-guardrails.md` | Agent | yes | `02` §S2/§S8 | CI, PR template, CODEOWNERS | Did you enable branch protection and required checks? |
| 5 | `14-data-model.md` | Plan then Agent | no | `ARCHITECTURE.md`, ADRs | schema, migrations, seed | Approve the entity list, including the added Business and Operator tables. |
| 6 | `15-auth-permissions.md` | Plan then Agent | no | ADR-003 | auth, guards, permission matrix tests | Is the login method approved (SR-02)? |
| 7 | `16-cross-cutting-foundations.md` | Plan then Agent | no | `02` §S1/§S5/§S6 | logger, envelope, limits, health | Do FW-05 numbers exist? |
| 8 | `20-feature-F1.md` | Plan then Agent | yes | `PILOT_SPEC.md` F1 | form builder; **golden example** | Review closely: every later prompt imitates this. |
| 9 | `21-feature-F2.md` | Plan then Agent | yes | `PILOT_SPEC.md` F2 | publish, hosted page | Is the consent wording the client's (FW-04)? |
| 10 | `22-feature-F3.md` | Plan then Agent | yes | `PILOT_SPEC.md` F3 | submit path, consent record | Are spam mechanism and quota approved (FW-05)? |
| 11 | `23-feature-F4.md` | Plan then Agent | yes | F4, contract | delivery state machine, port, fake | Are retry bounds approved (FW-06)? |
| 12 | `30-integration-whatsapp.md` | Plan then Agent | yes | contract | adapter, signed webhook | Is the provider chosen (FW-02) and does it sign status callbacks? |
| 13 | `35-background-work.md` | Plan then Agent | yes | ADR-004 | worker, backoff, pause rule | Does the host run a long-lived process (SR-05)? |
| 14 | `38-ui-states-and-a11y.md` | Agent | yes | PRD, `02` §S4 | states, axe tests | |
| 15 | `39-privacy-consent-retention.md` | Plan then Agent | yes | `02` §S3 | retention job, erase script, inventory | Retention periods and minors question answered (FW-07, SR-06)? |
| 16 | `50`, `51`, `52` | Agent | yes each | `TESTING_STRATEGY.md` | unit, integration, e2e tests | Review the transition matrix against the docs. |
| 17 | `53-negative-security-privacy-tests.md` | Agent | **yes, fresh, docs only** | docs, `02` | security tests | Who reviews every test? |
| 18 | `54`, `56`, `57` | Agent | yes each | docs | race tests, a11y and perf evidence | |
| 19 | `55-test-evidence-register.md` | Agent | yes | `TESTING_STRATEGY.md` | `docs/engineering/TEST_EVIDENCE.md` | Who is the named reviewer? |
| 20 | `60`, `61`, `63` | Agent | `60` same chat; `61`, `63` fresh | diff, docs | clean-ups, security findings, dependency list | Triage findings. |
| 21 | `62-independent-review.md` | Read-only | **yes, fresh** | docs | findings list | Which findings must be fixed before M2? |
| 22 | `70-deployment-staging.md` | Plan then Agent | yes | `DEPLOYMENT.md` | staging deploy, smoke record | Staging host and sandbox credentials ready (you enter them)? |
| 23 | `71-backup-restore-runbook.md` | Plan then Agent | yes | `DEPLOYMENT.md` | scripts, drill, `docs/operations/RUNBOOK.md` | Counsel to review breach steps. |
| 24 | `72-handover-docs.md` | Agent | yes | `HANDOVER.md` | as-built, inventory, secrets, limitations | Support contact supplied? |
| 25 | `73-release-gate-audit.md` | Read-only then proposal | yes | `SCOPE.md`, evidence | `_state/GATE-AUDIT-<M>.md` | Apply proposed doc updates yourself, if evidence supports them. |
| — | `90`, `91`, `92`, `93` | on demand | yes | see file | bugfix, change check, resume, dependency bump | |

Use Plan Mode for `10`, `11`, `91` and the review prompts (`61`, `62`, `73`). Run `53` and `62` in fresh chats.

## 3. Traceability: case → prompt → level

U unit, I integration, E e2e, S staging or manual evidence. Docs' own case IDs come from `docs/engineering/TESTING_STRATEGY.md`; FW-ST and FW-SEC number its unnumbered checks in listed order; the last seven are added by this suite.

| Case | Owning prompt(s) | Level |
|---|---|---|
| FW-F1-P | 20, 52 | U+I, E |
| FW-F1-F | 20, 53 | U+I |
| FW-F2-P | 21, 52 | U+I, E |
| FW-F2-F | 21, 53 | U+I |
| FW-F3-P | 22, 52 | U+I, E |
| FW-F3-F | 22, 53 | U+I |
| FW-F4-P | 23, 30, 35, 52 | U, I, E |
| FW-F4-F | 23, 30, 35, 52, 54 | U, I, E |
| FW-ST-01 transitions | 50 | U (property) |
| FW-ST-02 same payload and job twice | 54 | I |
| FW-ST-03 timeout after acceptance | 54 | I |
| FW-ST-04 schema edit after publish | 21, 22 | I |
| FW-SEC-01 access matrix | 15, 53 | I |
| FW-SEC-02 consent and log exclusion | 22, 16, 53 | U+I |
| FW-SEC-03 limits and malformed input | 22, 16, 53 | U+I |
| FW-SEC-04 staging, restore, representative run | 70, 71, 55 | S |
| FW-WH-01 forged webhook | 30, 53 | U+I |
| FW-WH-02 replayed event | 30, 54 | I |
| FW-WH-03 failure classification | 30, 35 | U+I |
| FW-AU-01 audit entries | 16, 20, 21, 23 | I |
| FW-PV-01 retention, erase, withdrawal | 39 | I |
| FW-A11Y-01 accessibility | 38, 56 | S |
| FW-PERF-01 performance smoke | 57 | S |

23 cases. The same table with statuses lives in `_state/PROGRESS.md`.

## 4. Open-decision register

Run `10` first. Owners must answer before the gated prompts. Items marked SR are gaps this suite found; they are not in the docs.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| FW-01 | Single destination: WhatsApp or one re-quoted alternative | Client owner + Studio lead | 11, 23, 30, 35, 70, M1 |
| FW-02 | WhatsApp provider, number, template and language, onboarding, sandbox or live | Client owner + provider | 23, 30, 35, 51, 70 |
| FW-03 | Fields, validation, select options, schema versioning, phone region | Client owner | 14, 20, 21, 22 |
| FW-04 | Consent wording, checkbox, evidence retention | Client owner | 14, 21, 22, 39 |
| FW-05 | Spam protection, quota, rate limits, rejection behaviour | Client owner + Studio lead | 14, 16, 22, 57, 70 |
| FW-06 | Recipient, retry and idempotency, failure owner | Client owner | 14, 23, 30, 35, 54 |
| FW-07 | Retention, sensitive fields excluded from logs and exports | Client owner | 14, 16, 22, 39, 53, 71 |
| FW-08 | Single-destination boundary | Resolved | do not add Sheets or email |
| FW-09 | Named signatory, representative fixtures | Client owner | 52, 55, 57, 71, 72, M2/M3 |
| FW-10 | Tax, revisions, warranty, support, IP terms | Studio lead + Client owner | 63, 72, 73 (commercial gate) |
| SR-01 | Recipient is one fixed internal number; respondents not messaged | Client owner | 23, 30, 35 |
| SR-02 | Operator accounts: scripted creation, email and password | Client owner + Studio lead | 14, 15 |
| SR-03 | Duplicate submissions via client token | Client owner | 14, 22, 54 |
| SR-04 | Rejected submissions not stored | Client owner | 14, 22 |
| SR-05 | Host supports a long-running worker and raw-body webhooks | Client owner | 11, 35, 70 |
| SR-06 | Minors: adults only unless owner says otherwise | Client owner | 22, 39 |
| SR-07 | Answers all sensitive; withdrawal, access and erase are operator-run | Client owner | 16, 39, 53 |
| SR-08 | One form per business | Studio lead | 15, 20 |
| SR-09 | Status vocabulary (Form, Submission, Delivery) | Studio lead | 14, 20, 21, 23 |
| SR-10 | Form schema version and slug live in the database, not env | Studio lead | 12, 14 |
| SR-11 | Ambiguous provider timeout handling | Client owner + provider | 23, 30, 35, 54 |

## 5. Human-only tasks
Client accounts and hosting; WhatsApp/Meta business account, number, template approval, sandbox and live credentials; entering credentials into the host's secret store; consent wording, retention periods and spam or quota numbers; DNS and TLS; production deployment and production credentials; branch protection, required checks and reviewer assignment; legal and compliance review by the client's counsel; naming the acceptance signatory and recording acceptance; payments and tax treatment (never mark funds received from a screenshot); removing developer access after handover; publishing any case study.

## 6. Operating the agent safely
- Use a sandbox or dev container. Never auto-accept destructive commands (`curl | sh`, force-push, dropping a non-disposable database, deleting outside the repo).
- No production credentials and no real respondent data in any session. Keep `.env*` out of agent context (`.cursorignore`, created by `12`).
- Read every file in each diff before committing. Check protected files and invisible characters.
- Record the AI tool and model in each PR description, never in code.

## 7. Working rules
- One stage per chat for long stages. Commit after each green stage.
- If the agent drifts, revert and refine the prompt. Do not patch with follow-up messages.
- Test prompts never edit existing tests. Security tests (`53`) are written from the docs and reviewed by you.
- The planning docs (`docs/`, `internal-files/`) are never edited by agents. `73` only proposes updates.

## 8. Skipped prompts
- `32-payments.md` — skipped: PAYMENTS is NO; the product takes no payments (the ₹26,000 is the studio price).
- `33-files-and-storage.md` — skipped: FILE_UPLOAD and PDF_OR_DOCX_EXPORT are NO; uploads are excluded in `docs/product/SCOPE.md`. The docs mention "exports" and "private submission/export storage if approved" with no feature behind them; do not build one without a change request (`91`).
- `34-llm-features.md` — skipped: no model API (`README.md`).
- `36-realtime-or-live-updates.md` — skipped: REALTIME is NO; the docs name no live mechanism. Operator screens show state on load and after actions.

## 9. Known doc gaps and standards conflicts
1. "Worker validates/stores" (`PILOT_SPEC.md` F3) versus a synchronous submit path (`ARCHITECTURE.md`, ADR-004). Handling: validation and storage run in the submit request; the worker only delivers.
2. `delivered_or_retry` is one lifecycle label, not a status list. Handling: SR-09 assumed statuses. "Unpublish" appears in F2 without a state; SR-09 adds `unpublished`.
3. "Approved duplicate behavior" (`TESTING_STRATEGY.md`) is undefined. Handling: SR-03.
4. No Business or Operator entity, no operator provisioning or login method. Handling: SR-02.
5. Destination recipient versus "WhatsApp follow-up": unclear whether respondents receive messages. Handling: SR-01.
6. `FORM_SCHEMA_VERSION` and `PUBLIC_FORM_SLUG` as env names conflict with DB-versioned schema. Handling: SR-10.
7. `DEPLOYMENT.md` allows a "managed Next.js environment" but needs a long-running worker. Handling: SR-05.
8. Consent `ipOrPseudonymousEvidence` is ambiguous. Handling: pseudonymous (salted hash) unless FW-04 says otherwise.
9. Webhook signing is "where supported"; the provider decides (FW-02). Handling: stop if unsigned.
10. Provider idempotency support unknown; a timeout after acceptance can duplicate a message. Handling: SR-11, tests in `54`.
11. **Standards conflict:** the baseline requires access, correction, erasure and withdrawal hooks and a breach runbook; the docs have neither and exclude legal certification. Handling: minimal operator-run hooks in `39` and `71`; no portal; counsel reviews.
12. **Standards conflict:** the baseline wants minors handled as an owner gate; the docs are silent for a coaching audience. Handling: SR-06, adults only until answered.
13. **Standards conflict:** Argon2id and CSRF are required; ADR-003 says only "maintained operator authentication". Handling: baseline wins (`15`).
14. FW-10 (commercial) does not block code but blocks quote and contract; no LICENSE file is added until it closes.

## 10. For the client's counsel
Purpose, notice wording and consent evidence under India's DPDP Act 2023 and Rules 2025 (the sources reviewed state core duties start 13 May 2027; counsel confirms); whether respondent data sent through WhatsApp/Meta needs processor terms or has cross-border implications; retention periods and erasure on request or withdrawal; whether respondents may be minors (verifiable parental consent); breach-notification steps and the 72-hour report in `docs/operations/RUNBOOK.md`; WhatsApp/Meta messaging terms for template messages; IP, licence and warranty terms (FW-10). This suite builds technical measures only and claims no compliance.
