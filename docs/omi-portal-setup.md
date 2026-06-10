# Omi developer portal — field cheat sheet

Copy/paste values for **Eave Scam Guard** in the Omi app developer settings.

## External integration

| Field | Value |
|-------|-------|
| **Trigger event** | Transcript Processed |
| **Webhook URL** | `https://eave-api-ca-5045.greenbay-3e3a28be.canadacentral.azurecontainerapps.io/api/omi/transcript?omi_secret=YOUR_SECRET` |
| **Setup Completed URL** | `https://eave-api-ca-5045.greenbay-3e3a28be.canadacentral.azurecontainerapps.io/api/omi/setup-status?uid={uid}` |
| **Auth URL** | `https://www.eaveapp.ca/omi/start` |
| **App Home URL** | `https://www.eaveapp.ca/omi/callback` |
| **GitHub repository** | `https://github.com/bplogan/eave-omi` |

Replace `YOUR_SECRET` with the deployed `OMI_WEBHOOK_SECRET` (must match the Eave backend exactly).

## Setup instructions (suggested text)

```
1. Tap Setup to open the Eave setup page (OAuth via https://www.eaveapp.ca/omi/start).
2. Add 1–2 family members who should receive SMS alerts (include country code, e.g. +1).
3. Tap "Connect to Omi".
4. Return to the Omi app — Eave will monitor your conversations in real time and text your contacts only if a scam is detected.

No separate Eave login is required.

Security: Omi OAuth identifies you. Transcripts are sent over HTTPS for real-time scam detection. Family contacts are only texted on high-confidence scam detection — not for normal conversations. You choose who receives alerts.

Privacy: https://www.eaveapp.ca/privacy.html
Questions: support@eaveapp.ca
```

## Notification scopes

Enable **User Conversations** (required). User Name, User Facts, and User Chat are not required.

## Screenshots

Use the PNG files in [`screenshots/`](../screenshots/) for the marketplace listing.
