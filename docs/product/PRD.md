# Product requirements — Form2WhatsApp

Status: proposed for client confirmation. Budget envelope: ₹26,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Google Forms cannot send a WhatsApp follow-up. The pilot must prove one hosted, consented form and one reliable destination delivery. It must not imply three destination adapters at this price.

## Users and intended result

- **Form builder/operator:** builds/publishes the form, configures the single destination, reviews submissions/deliveries and retries failures.
- **Public respondent:** views the published form and submits valid answers with consent; cannot read submissions or configuration.
- **Worker/service:** validates submissions, applies spam/quota checks and delivers to the approved destination; cannot change form/destination.
- **Anonymous/public:** only the published form and submission endpoint. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Build one form from text, phone, email and select fields with required flags and a versioned schema.
2. **F2:** Publish a hosted form with a required, unchecked-by-default consent checkbox.
3. **F3:** Store validated submissions with schema version and consent evidence, protected by server-side validation, spam controls and quotas.
4. **F4:** Deliver each eligible submission to **one named destination: WhatsApp** (or one re-quoted alternative if WhatsApp is not approved), with provider status, bounded retry and idempotent delivery.

## Main user journey

The operator builds and publishes one form. A respondent submits valid answers and checks consent; the worker validates and stores the submission, then delivers the approved WhatsApp template to the configured recipient. The operator sees provider status and retries failures. Duplicate submissions/retries do not create duplicate deliveries, and raw sensitive answers stay out of logs. If WhatsApp is not approved, the client chooses one alternative and the studio re-quotes before build; Sheets and email are not included.

Domain lifecycle proposal: `draft → published → submitted → validated → delivered_or_retry`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove invalid submission, missing consent, spam/quota rejection, denied provider, failed delivery, duplicate retry and unauthorized submission access before go-live.
- Prove the published schema version and consent evidence are stored with the submission and that one submission/destination/template key produces one logical delivery.
- No unsupported claims of lead conversion, WhatsApp delivery guarantees or unlimited submissions. Agree numeric targets using client-approved representative submissions before acceptance.

## Dependencies and launch constraints

- The client supplies the single destination decision, WhatsApp template/onboarding or chosen provider credentials, consent wording, field validation, spam/quota limits and retention (`PILOT_SPEC.md` §3).
- WhatsApp is the proposed single destination. Sheets and email adapters move to a later priced phase; no all-channel bundle is included.
- File uploads, conditional logic and unlimited submissions are excluded.

## Non-functional baseline

Use HTTPS, server-side secrets, secure operator sessions, public rate limits/spam controls, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable form screens. Baseline workload is one business, one form and the approved quota, not an unlimited form platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. FW-01 through FW-07 and FW-09 are unresolved build/acceptance blockers; FW-10 is a commercial gate. FW-08 records the resolved single-destination boundary at ₹26,000, with Sheets/email deferred.
