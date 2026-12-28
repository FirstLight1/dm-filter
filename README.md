# Instagram DM Filter

An experimental Node.js webhook for classifying Instagram messages and shared Reels. I built this project with extensive AI assistance to explore automated moderation and message routing.

**Use a test account.** Live events can send real replies, reactions and notifications. Review the [classification instructions](classifier.js) and [response choices](server.js) before connecting any account.

## How a message moves through the app

1. [Express](server.js) verifies Meta webhook requests and reads the first messaging event in an entry. Senders outside the configured list are skipped.
2. For shared media, [instagram.js](instagram.js) can fetch captions and thumbnails through Meta. [classifier.js](classifier.js) sends message content and available media context to Anthropic.
3. The handler responds to the classification with a reply, a reaction or an [ntfy notification](notify.js). Notification contents may include message text. Choose a private destination and get consent before processing other people's messages.

## Test locally

Use Node.js 22 or 24. Tests mock external services and need local sockets.

```sh
git clone https://github.com/FirstLight1/dm-filter.git
cd dm-filter
npm ci
npm test
```

`npm run test:watch` runs Vitest while editing. Four expectations in [server.test.js](tests/server.test.js) currently differ from the implementation, covering `changes[]` events, unknown senders and the POKEMON and GYM response paths. Verify those decisions before relying on live behavior.

## Environment variables

| Variable | Description |
|---|---|
| `INSTAGRAM_PAGE_ACCESS_TOKEN` | Long-lived Page Access Token from Meta Developer Console |
| `INSTAGRAM_APP_SECRET` | App Secret for webhook signature verification |
| `WEBHOOK_VERIFY_TOKEN` | Any random string, used during webhook setup |
| `ANTHROPIC_API_KEY` | From console.anthropic.com |
| `NTFY_TOPIC` | Your private ntfy.sh topic name |
| `WHITELISTED_SENDER_IDS` | Comma-separated Instagram user IDs to monitor |

## Optional live configuration

Copy [.env.example](.env.example) to `.env`, fill in the values and start `npm run dev`. The default port is 3000. Use a test app in Meta's developer dashboard and subscribe to the `messages` field with the HTTPS callback `/webhook` and matching verification token. Keep the sender list empty until you are ready for real actions.

For Render deployment review [render.yaml](render.yaml), use `npm ci` and `npm start`, and set secrets through the platform. Keep webhook payloads, logs, access tokens and private notification topics out of issues and sample files.
