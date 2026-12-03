# Deployment, integrations and operations — Form2WhatsApp

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, WhatsApp account, database or production URL exists yet. Runtime: one Next.js full-stack application with one destination adapter, a bounded delivery worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and raw-body webhook support if delivery status is used, one PostgreSQL database and private submission/export storage if approved.
- One named destination: proposed WhatsApp with business number/provider, approved template/language and sandbox/live access (FW-01/FW-02). If WhatsApp is denied, one written re-quoted alternative is required before build.
- Client owner supplies form schema/validation (FW-03), consent wording/evidence retention (FW-04), spam/quota/rate limits (FW-05), destination recipient/retry/failure owner (FW-06), submission retention/sensitive fields (FW-07), representative fixtures and acceptance signatory.
- The client pays WhatsApp/Meta, hosting and message fees directly. No Google Sheets or email adapter is required.

## Provider-specific readiness

Close FW-01 to FW-07 before activation. Verify `../architecture/INTEGRATION_CONTRACT_WHATSAPP.md` in sandbox/test mode: approved destination recipient, template, delivery status and failure retry. Test consent enforcement, spam/quota rejection and duplicate submission/retry behavior. A provider failure must leave a visible retry state, not a false delivered status.

## Environment separation

Use separate synthetic development, staging and production forms, databases, WhatsApp senders and destination recipients. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `FORM_MAX_FIELDS`, `FORM_SCHEMA_VERSION`, `PUBLIC_FORM_SLUG` — approved form bounds and published version.
- `CONSENT_TEXT_VERSION`, `SUBMISSION_MAX_PER_FORM`, `SUBMISSION_RATE_LIMIT`, `SPAM_PROTECTION_MODE` — consent and abuse controls.
- `DESTINATION_TYPE=whatsapp`, `WHATSAPP_PROVIDER`, `WHATSAPP_API_BASE_URL`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_TEMPLATE_NAME`, `WHATSAPP_TEMPLATE_LANGUAGE`, `WHATSAPP_WEBHOOK_SECRET`, `DESTINATION_RECIPIENT` — single approved destination.
- `DELIVERY_MAX_ATTEMPTS`, `SUBMISSION_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — bounded retry, retention and sanitized logging.

Never commit respondent answers, consent records, destination tokens or session secrets. Use synthetic submissions until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and database access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed delivery worker with `npm run worker`. Configure the WhatsApp sandbox status webhook with signature verification where supported. Run F1–F4 smoke and failure cases: invalid schema, missing consent, spam/quota rejection, denied template and failed delivery.
4. Verify one consented submission end to end, server-side validation, provider message ID/status and idempotent retry. Replay the same submission/destination/template key and confirm no duplicate WhatsApp message. Confirm raw sensitive answers are absent from logs.
5. Deploy production only after client approval. Record version, migration, form/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client owner/technical contact owns database backups, WhatsApp account recovery and submission/consent retention. Proposed baseline until FW-07/FW-09 close: daily encrypted PostgreSQL backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Submission/consent/delivery retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe form validation/spam/quota rejections, delivery failures/old jobs, provider errors, database health and backup age. Alert through one client-approved channel without respondent answers or secrets. Track WhatsApp/hosting usage against the approved cap and pause delivery on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **WhatsApp outage/expired token:** pause delivery, preserve queued submissions, rotate/re-authorize and replay idempotently; verify no duplicate messages.
- **Spam/quota abuse:** unpublish or rate-limit the public form, preserve sanitized evidence, adjust approved controls and review affected submissions.
- **Respondent/data exposure:** revoke affected sessions/exports, stop public form/share, preserve sanitized evidence and notify the client owner under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
