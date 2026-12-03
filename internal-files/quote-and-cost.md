# Cost — Form2WhatsApp

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹26,000
- Total in paise for payment APIs: 2600000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,200 | 520000 |
| Implement the approved pilot workflow | ₹14,300 | 1430000 |
| Acceptance tests and defect corrections | ₹3,900 | 390000 |
| Deployment instructions and handover | ₹2,600 | 260000 |
| **Total** | **₹26,000** | **2600000** |

## Payment schedule
- Advance, on accepted quote: ₹13,000 (1300000 paise)
- Final, on the agreed review gate: ₹13,000 (1300000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Google Sheets and email destination adapters, all-channel bundles, file uploads, conditional logic and unlimited submissions. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| FW-01 single destination WhatsApp or re-quoted alternative | Client owner + Studio lead | Open — blocker | M1; blocks delivery |
| FW-02 WhatsApp provider/number/template/onboarding/mode | Client owner + provider | Open — blocker if WhatsApp; otherwise close the written re-quoted alternative | M1; blocks the one approved delivery path |
| FW-03 form fields/validation/options/schema versioning | Client owner | Open — blocker | M1; blocks form/submission |
| FW-04 consent wording/checkbox/evidence retention | Client owner | Open — blocker | M1; blocks publish/submission |
| FW-05 spam protection/quota/rate limits/rejection | Client owner + Studio lead | Open — blocker | M1; blocks submission |
| FW-06 destination recipient/retry/idempotency/failure owner | Client owner | Open — blocker | M1; blocks delivery |
| FW-07 submission retention/sensitive log exclusions | Client owner | Open — blocker | M1; blocks security acceptance |
| FW-09 acceptance signatory and form/submission fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| FW-08 single-destination boundary accepted at ₹26,000; Sheets/email are later | Studio lead + Client owner | Resolved for this pilot | Removed three-adapter burden; written in PRD/SCOPE |
| FW-10 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
