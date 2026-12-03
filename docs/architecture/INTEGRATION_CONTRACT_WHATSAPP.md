# Integration contract — WhatsApp submission delivery (Form2WhatsApp)

Status: **proposed; provider, business number, template and sandbox/live approval not yet confirmed**. Owner: Client owner + Studio lead. Close FW-01/FW-02/FW-06 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved WhatsApp provider; outbound delivery of an eligible validated submission to the single configured destination recipient, with delivery/failure status where supported. No inbound bot. |
| Sandbox vs live | Provider sandbox/test recipient first; live only after destination, template and client approval. |
| Credentials / scopes | Server-side token/secret reference with minimum send/status scopes; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider message ID and persist before acknowledging. |
| Idempotency | Unique submission + destination + template version key; retry/callback cannot create a second WhatsApp delivery. |
| Failure / timeout | Denied template, invalid recipient, provider timeout/rate limit or quota exhaustion leaves `delivered_or_retry` in retry state with sanitized evidence and no false delivered status. |
| Retry | Bounded backoff for transient failures; permanent failures stop for operator review. Manual retry reuses the same key. |
| Consent / template | The respondent's required consent is stored before delivery; only the approved template/language and destination recipient may be used. |
| Data limits | Message contains only approved submission fields; raw sensitive answers are excluded from logs and exports. No Google Sheets or email adapter is called. |
