# Handover — Form2WhatsApp

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹26,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for form build, hosted consent, validated submission and single-destination delivery |
| Live/staging application and worker | Not deployed | HTTPS URL, operator access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| WhatsApp destination and credentials | Not configured | Client-owned sender/template/recipient, sandbox/live evidence and rotated secrets |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named owner signatory and approval date |

## Product-specific artifacts to verify

- Versioned form schema with text/phone/email/select fields, required flags and validation.
- Hosted form with required unchecked-by-default consent and consent evidence; unpublished drafts are not public.
- Server-side validation, spam protection and submission quota evidence; rejected submissions do not become deliverable.
- Single-destination WhatsApp delivery with provider message ID/status and visible retry; retry evidence shows no duplicate message.
- Sensitive-answer log exclusion and permission evidence: respondent/worker cannot read submissions or change destination.

## Open integration/compliance gates

- FW-01: single destination WhatsApp or one re-quoted alternative — Client owner + Studio lead — **Open — blocker**.
- FW-02: WhatsApp provider, number, template/language, onboarding and sandbox/live mode — Client owner + provider — **Open — blocker if WhatsApp**.
- FW-03: form fields, validation, select options and schema versioning — Client owner — **Open — blocker**.
- FW-04: consent wording, required checkbox and evidence retention — Client owner — **Open — blocker**.
- FW-05: spam protection, submission quota, rate limits and rejection behavior — Client owner + Studio lead — **Open — blocker**.
- FW-06: destination recipient, delivery retry/idempotency and failure owner — Client owner — **Open — blocker**.
- FW-07: submission retention and sensitive fields excluded from logs/exports — Client owner — **Open — blocker**.
- FW-08: single-destination boundary accepted — Studio lead + Client owner — **Resolved for this pilot**.
- FW-09: named acceptance signatory and representative form/submission fixtures — Client owner — **Open — blocker**.
- FW-10: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, form/template versions, synthetic fixtures, delivery samples and known limitations. Invite the client to its own hosting and WhatsApp account rather than emailing passwords. Rotate temporary provider/session secrets and remove developer access only after the client verifies form, consent, delivery/retry and restore. Confirm submission/consent/delivery export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider sandbox/live mode, submission/message IDs, delivery status, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed Form2WhatsApp single-destination pilot for one coaching/lead-gen operator**. Do not call it built, provider-approved or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed respondent data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm destination/provider/template, form/consent/spam/quota/retention rules, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
