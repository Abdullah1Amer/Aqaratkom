# Security policy

## Secrets
All credentials (database URL, WhatsApp tokens, Meta app secret) are read from environment variables. `.env` is git-ignored; use `.env.example` as the template. A `.env` holding a local development database URL was committed in an earlier revision. It pointed at `localhost` only, but if that password is reused anywhere, rotate it.

## Webhooks
- `POST /webhook` verifies Meta's `X-Hub-Signature-256` HMAC when `WHATSAPP_APP_SECRET` is set, and refuses unsigned requests in production.
- Incoming messages are de-duplicated by message ID.

Known improvements: compare signatures with `crypto.timingSafeEqual`, and persist processed message IDs so de-duplication survives restarts.

## Reporting
Please report vulnerabilities privately via GitHub Security Advisories (Security → Report a vulnerability), not public issues.
