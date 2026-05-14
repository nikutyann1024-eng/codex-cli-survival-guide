# Codex Error Codes & Fixes

Quick lookup. Symptom → root cause → fix.

| Symptom | Root cause | Fix |
|---|---|---|
| `invalid_phone_number` after entering a number | Country not supported (especially +86) | Use US / UK / RU / IN |
| Verification page says `a code sent via WhatsApp` | Country routes WhatsApp, not SMS | Switch to a country that routes SMS |
| Code never arrives after many resend clicks | OpenAI silent rate limit | Stop clicking. Wait 15-20 min, try once |
| Number displays as `+44 0xxxx` or `+251 0xxxx` | OpenAI formatter inserts leading 0 | Manually remove the 0 from national part |
| `Token exchange failed: Country not supported` (403) after entering code | Egress IP region flagged | Clean residential IP, re-run from fresh session |
| ChatGPT works in browser, Codex CLI demands phone | Different entry points, different risk thresholds | The CLI gate is mandatory — no way around it |
| Repeated failures push account into stricter state | Risk score elevation from failed attempts | Wait 24 hours. Don't burn through numbers |
| Long-time ChatGPT user, suddenly asked for phone | OpenAI tightening risk gates Q1 2026 | Pass the gate once; doesn't mean compromise |
| Codex asks for phone on new device only | New-device verification trigger | Verify once on new device |
| "Already used" error on a previously verified number | One phone, multiple accounts cap | OpenAI limits phones per accounts |

## When nothing matches

If your symptom isn't in the table above, OpenAI may have temporarily tightened risk controls. Switching numbers usually doesn't help. **Wait a few hours and try once** typically works better than retrying immediately.

## Country code working list (as of 2026 Q2)

✅ Generally accepted: US (+1), UK (+44), Russia (+7), India (+91), most Western Europe
⚠️ Known formatter bugs: UK (+44), Ethiopia (+251) — leading 0 issue
❌ Not accepted: China mainland (+86) — hard no

## References

- [openai/codex issue #20161](https://github.com/openai/codex/issues/20161)
- [openai/codex issue #20351](https://github.com/openai/codex/issues/20351) (+251 formatter bug)
- [openai/codex discussion #20868](https://github.com/openai/codex/discussions/20868) (silent rate limit)
- [openai/codex issue #20884](https://github.com/openai/codex/issues/20884) (account limit)

Full diagnostic with screenshots: https://dogesms.com/blog/codex-phone-verification
