# Eave Scam Guard for Omi

Real-time scam detection for [Omi](https://omi.me) conversations, with SMS alerts to family contacts when high-confidence scam language is detected.

The **Eave backend is hosted and proprietary** — this repository documents the Omi marketplace integration, user setup flow, and operator configuration. It does not contain application source code or secrets.

## Links

| Resource | URL |
|----------|-----|
| Website | https://www.eaveapp.ca |
| Privacy policy | https://www.eaveapp.ca/privacy.html |
| OAuth entry (Omi Auth URL) | https://www.eaveapp.ca/omi/start |
| OAuth callback (Omi App Home URL) | https://www.eaveapp.ca/omi/callback |
| Family contact setup | https://www.eaveapp.ca/omi/setup.html |

Production API host: `https://eave-api-ca-5045.greenbay-3e3a28be.canadacentral.azurecontainerapps.io`

## How it works

1. User enables **Eave Scam Guard** in the Omi app and completes OAuth setup.
2. User adds 1–2 family SMS contacts on the Eave setup page.
3. During conversations, Omi sends **transcript batches** to Eave (`Transcript Processed` trigger).
4. Eave classifies transcripts in real time with AI.
5. If scam confidence exceeds the threshold, family contacts receive an **SMS alert** (normal conversations do not trigger notifications).

## Omi marketplace configuration

| Field | Value |
|-------|-------|
| Trigger event | **Transcript Processed** |
| Webhook URL | `POST /api/omi/transcript?omi_secret=…` (see [docs/integration.md](docs/integration.md)) |
| Setup Completed URL | `GET /api/omi/setup-status?uid={uid}` |
| Auth URL | `https://www.eaveapp.ca/omi/start` |
| App Home URL | `https://www.eaveapp.ca/omi/callback` |
| Notification scope | **User Conversations** (minimum) |

Full operator guide: [docs/integration.md](docs/integration.md)  
Omi portal cheat sheet: [docs/omi-portal-setup.md](docs/omi-portal-setup.md)

## Screenshots

Marketplace screenshots for the Omi app listing:

![Setup — add family contacts](screenshots/omi-screenshot-1-setup.png)

![Setup complete](screenshots/omi-screenshot-2-complete.png)

![Family SMS alert on iPhone lock screen](screenshots/omi-screenshot-3-alert.png)

## Security & privacy

- Setup uses **Omi OAuth** — no separate Eave password.
- All traffic uses **HTTPS (TLS)**.
- Omi sends **conversation transcripts** for real-time scam analysis; family contacts are only SMS-notified on high-confidence scam detection.
- Users choose who receives alerts (up to two contacts).

## Support

Questions: [support@eaveapp.ca](mailto:support@eaveapp.ca)

## License

Documentation in this repository is provided for transparency around the Omi integration. The Eave service, backend, and hosted infrastructure are proprietary © Eave / Northlo.
