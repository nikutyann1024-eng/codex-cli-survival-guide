# Codex Phone Verification — Diagnostic Reference

A complete reference for the phone verification wall on OpenAI Codex CLI. Covers root causes, error-to-fix mapping, country compatibility, and the 5-step practical walkthrough.

## TL;DR

Codex doesn't issue its own verification code. The check firing is OpenAI's account-layer verification. Codex is just where the wall happens to be in front of you.

So when you go to get an SMS verification:
- Look for **OpenAI / ChatGPT**, not "Codex"
- Same SMS pipeline, same number type, same account system

## Same account, different risk threshold

The most common pattern: **ChatGPT works fine in the browser. Codex CLI immediately demands a phone number.** Same account.

OpenAI's risk model isn't uniform across entry points. Codex CLI, new-device sign-ins, and API key creation get tighter risk gates than browser chat — because that's where the abuse scripts concentrate. Your account didn't change. The gate did.

## Which countries actually work

| Country code | Status | Notes |
|---|---|---|
| +1 (US) | ✅ Generally works | Routes SMS reliably |
| +44 (UK) | ⚠️ Watch formatter bug | OpenAI sometimes inserts leading 0 |
| +7 (Russia) | ✅ Number step accepts | IP region check may catch you later |
| +91 (India) | ✅ Generally works | |
| +33, +49, +34, +39 (Western Europe) | ✅ Usually accepts | Mix of SMS / WhatsApp routing |
| +251 (Ethiopia) | ⚠️ Known leading-0 bug | GitHub issue tracking |
| +86 (China mainland) | ❌ Hard no | Returns `invalid_phone_number` every time |

The "allowed country" list shifts slightly by account, time, and IP. +86 has been consistently rejected.

## The 4 culprits when SMS doesn't arrive

### 1. Country routes via WhatsApp, not SMS

For some country codes, OpenAI sends the code over WhatsApp rather than SMS. If your number is on an SMS-only channel, the code never lands — OpenAI never sent it over SMS.

**Tell:** Verification screen says *"a code has been sent to ... via WhatsApp"*.

**Fix:** Switch country. US / UK / RU numbers generally route SMS.

### 2. Silent rate limit on resend

OpenAI's backend throttles repeated resend requests quietly. No UI error — the request just disappears. Confirmed in the openai/codex GitHub discussion threads as the dominant cause of "code never arrives" reports.

**Fix:** Stop clicking. Wait 15-20 minutes. Try once. That single click after cooldown usually goes through.

### 3. Region-specific format bugs

- **UK (+44):** OpenAI sometimes inserts a leading 0 after the country code, producing a number it can't deliver to. Workaround: drop the leading 0 from the national part manually.
- **Ethiopia (+251):** Same leading-0 bug, with an open GitHub issue tracking it.

If you're on a less common country code and nothing arrives, suspect the format before suspecting the number.

### 4. A 403 "country not supported" usually means IP, not number

After successfully entering the code, hitting `Token exchange failed: Country, region, or territory not supported` (403)? That's an IP issue, not a number issue. OpenAI does a final region check on your egress IP. Shared proxies and flagged residential IPs get caught here.

**Fix:** Clean, reserved residential IP. Re-run verification.

## 5-step walkthrough

1. Find an SMS service that handles OpenAI / ChatGPT verification (e.g., dogesms.com; many work)
2. Pick a country — prefer US / UK / RU for SMS routing
3. Paste the number into OpenAI's verification page (don't add a leading 0 to +44 or +251)
4. Wait for the code on the service side (don't hammer OpenAI's resend button)
5. Enter the code in OpenAI to finish

If the page says *"a code sent via WhatsApp"*, that's a country routing issue — go back to step 2 and switch country.

## What SMS verification does NOT guarantee

SMS verification clears the code-entry step. It doesn't guarantee:
- Codex access for your account
- ChatGPT Plus eligibility
- API credits
- Model availability

Those are decisions OpenAI makes at other layers. Useful framing: SMS verification is one specific gate, not the whole permission system.

## References

- [openai/codex issue #20161 — Phone number verification doesn't work](https://github.com/openai/codex/issues/20161)
- [openai/codex issue #20351 — +251 leading-zero formatter bug](https://github.com/openai/codex/issues/20351)
- [openai/codex discussion #20868 — Silent rate limit on resend](https://github.com/openai/codex/discussions/20868)
- [openai/codex issue #20884 — Phone verification rant / 3 Plus accounts limit](https://github.com/openai/codex/issues/20884)

Full version with screenshots: https://dogesms.com/blog/codex-phone-verification
