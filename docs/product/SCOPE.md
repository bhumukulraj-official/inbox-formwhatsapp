# Scope and commercial plan — Form2WhatsApp

**Proposed bounded pilot, pending client acceptance.** Price: **₹26,000**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** One form built from text, phone, email and select fields with required flags and a versioned schema.
2. **F2:** One hosted form with a required, unchecked-by-default consent checkbox.
3. **F3:** Validated submission storage with schema version, consent evidence, spam protection and submission quotas.
4. **F4:** Delivery to **one named destination: WhatsApp** (or one re-quoted alternative if WhatsApp is not approved), with provider status, bounded retry and idempotent delivery.

One business, one form, one hosted page, one named destination and one production environment. The original “WhatsApp + Sheets + Email” wording is narrowed to one destination; the other adapters are not silently included.

## Explicitly excluded / later phase

Google Sheets and email destination adapters, all-channel bundles, file uploads, conditional logic and unlimited submissions. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹5,200 |
| Implement the approved pilot workflow | ₹14,300 |
| Acceptance tests and defect corrections | ₹3,900 |
| Deployment instructions and handover | ₹2,600 |
| **Total** | **₹26,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, AI usage, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Single destination, provider/template/mode, schema/consent, spam/quota and retention confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F4 demonstrated on staging with invalid submission, missing consent, spam/quota, denied provider, failed delivery and duplicate retry evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and sanitized provider delivery records | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹13,000 on accepted quote/agreement; 50% ₹13,000 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms the single destination and provider access. Estimate duration after M1. Sheets/email adapters, extra forms/destinations, higher quotas or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- Exactly one destination is configured. WhatsApp is proposed; an alternative requires one written re-quote, not three adapters.
- Consent is required server-side; raw sensitive answers are not logged.
- No delivery is marked successful without provider evidence; retries are idempotent.
- Spam protection and submission quotas are active before the hosted form is exposed.
