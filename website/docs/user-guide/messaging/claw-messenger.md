# Claw Messenger (iMessage / RCS / SMS)

Connect Hermes to Apple iMessage, RCS, and SMS via [Claw Messenger](https://clawmessenger.com/) (a hosted gateway that exposes iMessage / RCS / SMS as a single REST + webhook API). No Mac is required to run the gateway.

## Prerequisites

- A Claw Messenger account ([clawmessenger.com](https://clawmessenger.com/))
- An API key (created in the Claw dashboard under **Settings → API Keys**)
- A registered sender number (assigned automatically on signup, or bring your own on agency / enterprise plans)
- Network connectivity from Claw's webhook to your Hermes gateway (a public URL, or a tunnel like Cloudflare / ngrok during development)

## Setup

### 1. Create a Claw Messenger account

Sign up at [clawmessenger.com](https://clawmessenger.com/). The default sender supports iMessage, RCS, and SMS routing on the same number, with automatic fallback when the destination handset cannot receive iMessage.

### 2. Get your API key and sender

In the Claw dashboard:
- **Settings → API Keys** (note the `CLAW_API_KEY`)
- **Numbers** (note the assigned sender, e.g. `+12053690702`)

### 3. Configure Hermes

Run the setup wizard:

```bash
hermes gateway setup
```

Select **Claw Messenger (iMessage / RCS / SMS)** and enter your API key and sender number.

Or set environment variables directly in `~/.hermes/.env`:

```bash
CLAW_API_KEY=clw_live_xxxxxxxxxxxxxxxx
CLAW_SENDER=+12053690702
```

### 4. Register the inbound webhook

Claw delivers inbound messages via webhook. By default Hermes binds a listener at `http://127.0.0.1:8646/claw-webhook`. Expose it publicly (Cloudflare Tunnel, ngrok, or a reverse proxy) and set the resulting URL in the Claw dashboard under **Settings → Webhooks**, or via the Claw API:

```bash
curl -X POST https://api.clawmessenger.com/v1/webhooks \
  -H "Authorization: Bearer $CLAW_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://your-host.example.com/claw-webhook", "events": ["message.received"]}'
```

Hermes verifies each request using the signing secret returned at webhook creation. Store it as `CLAW_WEBHOOK_SECRET` in `~/.hermes/.env`.

### 5. Authorize Users

Choose one approach:

**DM Pairing (recommended):**
When someone messages your Claw sender, Hermes automatically sends them a pairing code. Approve it with:
```bash
hermes pairing approve claw <CODE>
```
Use `hermes pairing list` to see pending codes and approved users.

**Pre-authorize specific users** (in `~/.hermes/.env`):
```bash
CLAW_ALLOWED_USERS=user@icloud.com,+15551234567
```

**Open access** (in `~/.hermes/.env`):
```bash
CLAW_ALLOW_ALL_USERS=true
```

### 6. Start the Gateway

```bash
hermes gateway run
```

Hermes will connect to Claw, validate the API key, register the webhook (if it has changed), and start listening for inbound messages.

## How It Works

```
iPhone / iPad / Mac → Apple Push → Claw Messenger → Webhook → Hermes
Hermes → Claw REST API → Carrier / iMessage / RCS network → Recipient
```

- **Inbound:** Claw posts a signed webhook to the Hermes listener on every received message. No polling.
- **Outbound:** Hermes calls `POST /v1/messages` on the Claw REST API. Claw picks the best route (iMessage → RCS → SMS) per recipient and reports back which route was used.
- **Media:** Images, voice messages, videos, and documents are supported in both directions. Inbound attachments are downloaded and cached locally for the agent to process.

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `CLAW_API_KEY` | Yes | (none) | Claw Messenger API key |
| `CLAW_SENDER` | Yes | (none) | Assigned or bring-your-own sender number |
| `CLAW_WEBHOOK_SECRET` | Yes | (none) | Webhook signing secret (from Claw dashboard) |
| `CLAW_API_BASE` | No | `https://api.clawmessenger.com/v1` | API base URL |
| `CLAW_WEBHOOK_HOST` | No | `127.0.0.1` | Webhook listener bind address |
| `CLAW_WEBHOOK_PORT` | No | `8646` | Webhook listener port |
| `CLAW_WEBHOOK_PATH` | No | `/claw-webhook` | Webhook URL path |
| `CLAW_HOME_CHANNEL` | No | (none) | Phone/email for cron delivery |
| `CLAW_ALLOWED_USERS` | No | (none) | Comma-separated authorized users |
| `CLAW_ALLOW_ALL_USERS` | No | `false` | Allow all users |
| `CLAW_TENANT_ID` | No | (none) | Sub-tenant scope for agency / multi-tenant deployments |

Auto-marking messages as read is controlled by the `send_read_receipts` key under `platforms.claw.extra` in `~/.hermes/config.yaml` (default: `true`). There is no corresponding environment variable.

## Features

### Text Messaging
Send and receive messages on iMessage, RCS, and SMS through the same sender. Markdown is automatically stripped for clean plain-text delivery on SMS-fallback routes.

### Rich Media
- **Images:** Photos delivered as iMessage / MMS / RCS attachments
- **Voice messages:** Audio files sent as iMessage voice messages where supported, MP3 attachments otherwise
- **Videos:** Video attachments
- **Documents:** Files sent as iMessage / RCS attachments

### Tapback Reactions
Love, like, dislike, laugh, emphasize, and question reactions on iMessage and RCS recipients.

### Typing Indicators
Shows "typing..." while the agent is processing on iMessage and RCS.

### Read Receipts
Marks messages as read after processing on iMessage and RCS.

### Chat Addressing
You can address chats by email or phone number. Claw resolves them to the correct route (iMessage / RCS / SMS) automatically. No need to specify the transport.

### Multi-tenant routing
For agency or reseller deployments, set `CLAW_TENANT_ID` per Hermes instance. Claw routes inbound messages to the correct tenant based on the registered recipient number, so a single Claw sender can fan out to many isolated Hermes agents.

## Pricing

Claw Messenger starter plans begin at $5 / month (250 messages included). Agency plans use a $3 / month per active sub-tenant model with 1,000 messages included per sub-tenant. See [clawmessenger.com/pricing](https://clawmessenger.com/pricing) for current tiers.

## When to use this vs BlueBubbles

Both integrations connect Hermes to iMessage. They optimize for different setups:

- **[BlueBubbles](bluebubbles.md)** runs locally on a Mac that you own. It is the right choice when you want full self-hosting, already have a Mac that stays on, and want zero third-party message routing.
- **Claw Messenger** is hosted, requires no Mac, and adds RCS and SMS on the same sender. It is the right choice when you want one number that reaches every handset, do not want to operate a Mac server, or need multi-tenant routing for an agency / reseller deployment.

## Troubleshooting

### "API key rejected"
- Verify the key in the Claw dashboard under **Settings → API Keys** has not been rotated
- Check that `CLAW_API_KEY` in `~/.hermes/.env` matches exactly (no trailing whitespace)
- Confirm the key has not been scoped to a different tenant than `CLAW_TENANT_ID`

### Messages not arriving
- Check that the webhook URL is reachable from the public internet (`curl` it from another host)
- Verify the webhook is registered in the Claw dashboard under **Settings → Webhooks** and that `events` includes `message.received`
- Confirm `CLAW_WEBHOOK_SECRET` matches the secret shown next to the webhook in the dashboard
- Check `hermes logs gateway` for signature-verification errors (or `hermes logs -f` to follow in real-time)

### Outbound messages reported as `delivery_failed`
- The recipient handset may not support the attempted route. Claw reports the attempted route on the response payload (`route: imessage | rcs | sms`). When iMessage and RCS both fail, Claw falls back to SMS automatically; persistent failures usually indicate an invalid number or a carrier block.
- Check the message status endpoint: `GET /v1/messages/{id}` returns the delivery timeline.

### Pairing codes not arriving
- Confirm the user's number is not on the `CLAW_ALLOWED_USERS` denylist
- Check that `CLAW_ALLOW_ALL_USERS` is unset (it short-circuits the pairing flow)
- Verify the inbound webhook is firing (see "Messages not arriving" above)
