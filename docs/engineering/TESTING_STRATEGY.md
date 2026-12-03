# Testing and acceptance — Form2WhatsApp

Status: **cases defined; execution not yet recorded**. Use approved synthetic respondents and the selected provider sandbox/test recipient. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| FW-F1-P / FW-F1-F | Build one form | **Pass:** valid text/phone/email/select fields, required flags and consent text save as a versioned draft. | **Fail:** duplicate field keys, missing select options, invalid phone/email rule or over-limit fields are rejected with field errors; respondent/worker cannot edit; cross-business access is denied. |
| FW-F2-P / FW-F2-F | Publish with consent | **Pass:** a valid schema publishes to the hosted slug with an unchecked required consent box and a recorded schema version. | **Fail:** invalid schema cannot publish; publish failure leaves the prior live version unchanged; public cannot access drafts; only operator can publish/unpublish. |
| FW-F3-P / FW-F3-F | Store validated submissions | **Pass:** a valid consented submission is stored once with schema version and consent evidence; the operator can read it. | **Fail:** missing consent, invalid fields, spam or quota rejection creates no deliverable submission and shows a safe error; respondent cannot list submissions; raw sensitive answers are absent from logs. |
| FW-F4-P / FW-F4-F | Deliver to one destination | **Pass:** the worker sends the approved WhatsApp template to the configured recipient and stores provider ID/status. | **Fail:** denied template, invalid recipient, timeout/rate limit or quota exhaustion leaves visible retry state and no false delivered status; retry does not duplicate the message; worker cannot change destination. |

## State, provider and idempotency checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including invalid/spam/quota rejection, publish versioning and permanent delivery failure.
- Submit the same payload twice and retry the same delivery job; confirm the approved duplicate/idempotency behavior and no duplicate WhatsApp message.
- Simulate provider timeout after acceptance, then retry with the same idempotency key; confirm one logical delivery.
- Verify schema edits after publish do not change the live form until republished and that submissions retain their schema version.

## Security and operational checks

- Public can only view/submit the published form; respondent cannot read submissions, configuration or delivery status; cross-business access is denied.
- Consent is required server-side and evidence is retained; logs/exports exclude raw sensitive answers and provider secrets.
- Rate limits, spam controls and quotas are exercised; input limits cover long text, malformed phone/email and HTML/script.
- Staging smoke, backup restore and one representative form/submission/delivery verification are recorded before M3. Sandbox versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, duplicate-delivery or data-loss defect is accepted. The business owner approves F1–F4, the single destination, consent/spam/quota policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Submission evidence | Schema version, consent evidence, validation/spam/quota outcome and sanitized submission ID |
| Delivery evidence | Destination/template version, sanitized provider status, retry/idempotency result |
| Handover | Accepted limitations, retention owner and client signatory |
