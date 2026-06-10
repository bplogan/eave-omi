# Omi × Eave Scam Guard — Integration Guide

Phase 1 marketplace app: Omi streams conversation transcripts to Eave; Eave classifies in real time and texts family contacts when scam patterns are detected.

## URLs (production)

| Purpose | URL |
|---------|-----|
| OAuth auth entry (Omi **Auth URL**) | `https://www.eaveapp.ca/omi/start` |
| OAuth return (Omi **App Home URL**) | `https://www.eaveapp.ca/omi/callback` |
| User setup (after OAuth) | `https://www.eaveapp.ca/omi/setup.html?ticket=…` |
| Setup complete check (Omi polls) | `GET https://<api>/api/omi/setup-status?uid={OMI_USER_ID}` |
| Transcript webhook | `POST https://<api>/api/omi/transcript?omi_secret={SECRET}` |

Omi appends `&uid={OMI_USER_ID}` to the webhook URL. If your base URL already has `?omi_secret=…`, the backend normalizes malformed queries like `omi_secret=abc?uid=xyz`.

Current API host: `https://eave-api-ca-5045.greenbay-3e3a28be.canadacentral.azurecontainerapps.io`

## Omi Developer Mode configuration

1. **Auth URL** — OAuth entry point:
   ```
   https://www.eaveapp.ca/omi/start
   ```

2. **App Home URL** — OAuth callback (Omi redirects here with `uid` + `state`):
   ```
   https://www.eaveapp.ca/omi/callback
   ```

3. **Setup Completed URL** — Omi polls before enabling the integration:
   ```
   https://eave-api-ca-5045.greenbay-3e3a28be.canadacentral.azurecontainerapps.io/api/omi/setup-status?uid={uid}
   ```
   Response: `{ "is_setup_completed": true }` when the Omi uid is linked and at least one family SMS contact exists.

4. **Webhook URL** — configure (replace secret with your deployed value):
   ```
   https://eave-api-ca-5045.greenbay-3e3a28be.canadacentral.azurecontainerapps.io/api/omi/transcript?omi_secret=<OMI_WEBHOOK_SECRET>
   ```
   **Trigger event:** Transcript Processed  
   Omi will append `&uid=…` automatically. Do not put `uid` in the base URL.

## User flow (OAuth-protected)

1. User taps setup in Omi → browser opens **Auth URL** (`/omi/start`).
2. Page redirects to `GET /api/omi/oauth/start` → Omi OAuth consent.
3. Omi redirects to **App Home URL** (`/omi/callback?uid=…&state=…`).
4. Callback forwards to `GET /api/omi/oauth/callback` → signed **setup ticket** → `setup.html?ticket=…`.
5. Setup page loads `GET /api/omi/setup-session?ticket=…` for prefill.
6. User adds 1–2 family SMS contacts and taps **Connect to Omi** → `POST /api/omi/setup` with `setup_ticket`.
7. Returns to Omi; `setup-status` returns `is_setup_completed: true`.
8. Omi sends transcript batches to the webhook during conversations.

No separate Eave login — identity is established via Omi OAuth and a short-lived HMAC setup ticket.

### Setup API

```
POST /api/omi/setup
Content-Type: application/json

{
  "setup_ticket": "<from setup.html after OAuth>",
  "notify_token": "<optional, reuse on re-setup>",
  "contacts": [
    { "name": "Sarah", "phone": "+15551234567" }
  ]
}
```

When `OMI_APP_ID` and signing secret are configured, `setup_ticket` is **required**.

## Webhook body formats

Accepted JSON:

```json
[{"text": "segment one"}, {"text": "segment two"}]
```

or

```json
{"segments": [{"text": "..."}]}
```

Optional conversation id fields: `session_id`, `conversation_id`, `conversationId`, `sessionId`.

## Alerts

When classification confidence exceeds `SCAM_CONFIDENCE_THRESHOLD` (default 0.75):

- SMS to each enabled family contact for the household (Twilio must be configured on the Eave backend).
- ntfy push to the household topic (optional; Omi users typically rely on SMS).

SMS body format: `Possible scam in progress!` plus a short reason. Full transcripts are not included in SMS.

## Environment variables (operator)

See [.env.example](../.env.example). These are configured on the **hosted Eave backend**, not in this repo.

| Variable | Purpose |
|----------|---------|
| `OMI_WEBHOOK_SECRET` | Webhook auth + setup ticket signing (required in production) |
| `OMI_APP_ID` | Omi marketplace app id for OAuth setup |
| `CORS_ALLOWED_ORIGINS` | Must include `https://www.eaveapp.ca` |
| Twilio secrets | Required for SMS alerts |

## Health check

`GET /healthz/deps` on the API host includes `omi_webhook.configured`, `omi_oauth.configured`, and related flags.

## Known limitations (Phase 1)

- Session state is in-memory per container replica (restarts / multi-replica may split sessions).
- Setup is web-only (no Flutter UI for Omi users).
- Keyword triage runs but does not trigger alerts for Omi (LLM path only).
