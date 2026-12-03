# Pilot specification — Form2WhatsApp

Status: **Proposed for client confirmation**. Price: **₹26,000**. Buyer: Coaching / Lead Gen Agency. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Google Forms cannot send a WhatsApp follow-up. The buyer is a coaching or lead-generation operator. The buyer pays the studio **₹26,000**; tax treatment is unconfirmed. The client pays WhatsApp/Meta, hosting and message fees directly.

### Current workflow and cost baseline

Today staff collect form responses in a spreadsheet and manually copy each lead into WhatsApp, often after a delay. Cost sits in repetitive handling, slow follow-up and separate form/messaging tools. Before M1, confirm submissions per month, handling minutes per lead, current tool spend and the approved WhatsApp conversation fees; no conversion or time-saving figure is claimed.

### Jobs to be done

1. Build one form from text, phone, email and select fields.
2. Publish a hosted form with a required consent checkbox and spam/quota protection.
3. Store validated submissions with consent evidence.
4. Deliver each eligible submission to **one named destination: WhatsApp** (or one re-quoted alternative if WhatsApp is not approved).

### Client-showable outcome

The client can publish one form, capture a consented validated submission and show a WhatsApp delivery with provider status or a visible retry. Duplicate submissions/retries do not create duplicate deliveries, and raw sensitive answers are not written to logs.

### Constraints and assumptions

- One business, one form, one hosted page, one named destination and one production environment. No file uploads, conditional logic, all-channel bundles or unlimited submissions.
- WhatsApp is the proposed single destination. Google Sheets and email adapters move to a later priced phase. If WhatsApp is not approved, the client must choose one alternative and the studio must re-quote before build; three adapters are not implied.
- The client supplies WhatsApp template/onboarding or the chosen provider credentials, consent wording, field validation, spam/quota limits and retention.
- Success means F1–F4 pass, invalid/spam/duplicate submissions are handled, provider delivery/retry is visible and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Form builder/operator:** creates/edits the form, publishes it, configures the single destination, reviews submissions/deliveries and retries failures.
- **Public respondent:** can view the published form and submit valid answers with consent; cannot read submissions, configuration or delivery status.
- **Worker/service:** validates submissions, applies spam/quota checks and delivers to the approved destination; cannot change form/destination or mark success without provider evidence.
- **Anonymous/public:** same as respondent for the published form only; no admin/API access.

### F1 — Build one form

- **Actor:** Form builder/operator.
- **Input:** form title, text/phone/email/select fields, required flags, select options and consent text.
- **Output:** draft `Form` with a versioned schema.
- **Validation:** field count/type/length limits; unique field keys; select options required; phone/email formats; consent text required before publish.
- **Empty state:** a new form starts with no fields and cannot publish until the minimum valid schema and consent exist.
- **Error state:** invalid schema preserves the draft and shows field-level errors; it cannot be published.
- **Permission failure:** respondent/worker cannot edit the form; cross-business form access is denied.

### F2 — Publish hosted form with consent

- **Actor:** Operator publishes; respondent views.
- **Input:** valid form version and publish action; public slug.
- **Output:** hosted form with required consent checkbox and a published schema version.
- **Validation:** only a valid schema can publish; consent is required and unchecked by default; slug is unique and safe.
- **Empty state:** unpublished form shows no public page and a clear draft state.
- **Error state:** publish failure leaves the prior published version unchanged and shows a retryable error.
- **Permission failure:** only operator can publish/unpublish; public cannot access drafts or other forms.

### F3 — Store validated submissions

- **Actor:** public respondent submits; worker validates/stores.
- **Input:** published schema version, answers, consent flag, timestamp and spam/quota signals.
- **Output:** `Submission` in `validated` state with consent evidence and a submission ID, or a rejected/spam outcome.
- **Validation:** server-side field validation, consent required, payload/field limits, spam protection and business/form quota; raw sensitive answers are excluded from logs.
- **Empty state:** no submissions shows an empty operator list and the published form link.
- **Error state:** invalid input returns field errors without losing safe values; quota/spam rejection is explicit and does not create a deliverable submission.
- **Permission failure:** respondent cannot read/list submissions; cross-form or cross-business access is denied.

### F4 — Deliver to the one named WhatsApp destination

- **Actor:** worker delivers; operator reviews/retries.
- **Input:** validated submission, approved WhatsApp template/version, destination recipient and provider credentials.
- **Output:** `Delivery` with provider message ID, status, attempts and sanitized error.
- **Validation:** only the configured destination is allowed; template and recipient must be approved; idempotency key is submission + destination + template version.
- **Empty state:** no validated submissions means no delivery action.
- **Error state:** denied template, invalid recipient, provider timeout/rate limit or quota exhaustion leaves `delivered_or_retry` in retry state with visible evidence; no false delivered status.
- **Permission failure:** respondent cannot trigger/read delivery; worker cannot change destination; cross-business delivery is denied.

### State and action rules

`draft → published → submitted → validated → delivered_or_retry`

- Valid publish: `draft → published`; editing the published schema creates a new draft version and does not alter the live version until republished.
- Respondent submit: `published → submitted`; invalid/spam/quota rejection does not create a validated submission.
- Successful validation: `submitted → validated`; validation failure returns field errors to the respondent.
- Provider acceptance: `validated → delivered_or_retry` with delivered status; transient failure stays retryable with bounded backoff; permanent failure requires operator review.
- Retrying the same submission/destination/template key must not create a duplicate WhatsApp message.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| FW-01 | Single destination: WhatsApp (proposed) or one re-quoted alternative | Client owner + Studio lead | **Open — blocker** | Blocks F4 and M1; Sheets/email are later |
| FW-02 | WhatsApp provider, business number, template/language, onboarding and sandbox/live mode | Client owner + provider | **Open — blocker if WhatsApp** | Blocks F4 |
| FW-03 | Form fields, required/validation rules, select options and schema version behavior | Client owner | **Open — blocker** | Blocks F1/F3 |
| FW-04 | Consent wording, required checkbox and consent evidence retention | Client owner | **Open — blocker** | Blocks F2/F3 |
| FW-05 | Spam protection, submission quota, rate limits and rejection behavior | Client owner + Studio lead | **Open — blocker** | Blocks F3 |
| FW-06 | Destination recipient, delivery retry/idempotency and failure owner | Client owner | **Open — blocker** | Blocks F4 |
| FW-07 | Submission retention and sensitive fields excluded from logs/exports | Client owner | **Open — blocker** | Blocks security acceptance |
| FW-08 | Single-destination boundary is accepted at ₹26,000; Sheets/email are later | Studio lead + Client owner | **Resolved for this pilot** | Removed three-adapter burden; written in PRD/SCOPE |
| FW-09 | Named acceptance signatory and representative form/submission fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| FW-10 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved destination, provider, schema, consent, spam/quota, retention and acceptance-owner items must be closed before a development prompt is treated as build-ready.
