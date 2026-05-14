# codex-cli-survival-guide

A practical reference for getting through OpenAI Codex CLI's gates — phone verification, common errors, and the productivity workflow that actually works for AI coding.

Written by a developer who hit every wall and wrote down the fixes.

## What's in here

| Doc | What it covers |
|---|---|
| [`docs/phone-verification.md`](docs/phone-verification.md) | The phone verification wall — why it appears, what fixes each error, country compatibility |
| [`docs/beginner-guide.md`](docs/beginner-guide.md) | The 7 mistakes 90% of beginners make + 15 high-leverage techniques |
| [`docs/error-codes.md`](docs/error-codes.md) | Quick lookup: error message → root cause → fix |

## Why this exists

OpenAI tightened phone verification on Codex CLI / new-device sign-ins / API key creation in early 2026. A lot of long-time ChatGPT users suddenly got asked for phone verification — and many of them couldn't get the SMS code to arrive even after entering a valid number.

The community surfaced four real culprits (WhatsApp routing, silent resend throttle, format bugs, IP region check), but the info was scattered across GitHub issues, OpenAI Community forum threads, and Reddit. This repo consolidates the fixes plus the productivity workflow material that goes beyond "first you log in."

## TL;DR — the 4 culprits when SMS code doesn't arrive

1. **Country routes via WhatsApp, not SMS** — switch to a country that routes SMS (US / UK / RU generally do)
2. **Silent rate limit from spamming resend** — stop clicking, wait 15-20 min, try once
3. **Format bug (+44, +251)** — OpenAI inserts a leading 0; remove it manually
4. **403 after entering code = IP issue, not number** — use a clean residential IP

Full diagnostic table: [`docs/error-codes.md`](docs/error-codes.md).

## Services that work for the SMS step

For the SMS verification step itself, anything that handles OpenAI / ChatGPT verification works (Codex verification routes through OpenAI's account layer, so you select "OpenAI / ChatGPT" — there's no separate "Codex" service).

I personally used [dogesms.com](https://dogesms.com) — it had OpenAI / ChatGPT as a service card and worked. There are other services too; pick whichever you have access to.

## Contributing

If you hit a Codex error not covered here, open an issue. Pulls welcome for new country code observations, OpenAI API changes, or fix paths I missed.

## License

MIT
