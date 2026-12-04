---
title: "6 dev tool changes coming before February (2027)"
---

# 6 dev tool changes coming before February (2027)

Six official changes that can quietly break a student project between now and mid-February 2027. Every date below is from the vendor's own page, checked on 4 Dec 2026.

## 1. Google Custom Search JSON API ends: 1 Jan 2027
- **What:** the API is closed to new customers, and existing customers "have until January 1, 2027 to transition". Until then it gives 100 free queries a day, then $5 per 1,000 queries (up to 10k/day).
- **Affected:** any project or bot that gets Google web results through this API.
- **Do now:** find every call to `customsearch/v1`. Google points to Vertex AI Search for searching up to 50 domains; for full web search it says to contact Google.
- Official: https://developers.google.com/custom-search/v1/overview

## 2. Railway's railway.json / railway.toml stop: 1 Jan 2027
- **What:** Config as Code is deprecated. Existing `railway.json` / `railway.toml` files keep working for services that already use them until 2027-01-01. New services can't opt in.
- **Do now:** move the config to Infrastructure as Code in `.railway/railway.ts` (see "Migrating from Config as Code" in Railway's docs).
- Official: https://docs.railway.com/config-as-code

## 3. Gmail "Send as" for non-Google addresses: January 2027
- **What:** starting January 2027 (Google gives no exact day), Gmail ends sending from third-party email addresses, Gmailify, and POP fetching from third-party accounts. Google may restrict new set-ups before then.
- **Still works:** "Send as" for Google-hosted addresses, auto-forwarding from your other provider into Gmail, IMAP, and the Gmail mobile apps' access to other accounts.
- **Do now:** turn on auto-forwarding at your other provider, and send from that provider's own site/app or a desktop mail client over IMAP/SMTP. Google advises against unofficial workaround tools.
- Official: https://support.google.com/mail/answer/17101213

## 4. OpenAI GPT-4o and GPT-4.1 snapshots shut down: 14 Jan 2027
- **What:** `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`, `gpt-4o-mini-2024-07-18`, `gpt-4.1-2025-04-14` and `gpt-4.1-mini-2025-04-14` leave the API. Recommended replacement: `gpt-6-luna`. Fine-tunes of these follow the same schedule.
- **Also on that page:** `tts-1`/`tts-1-hd` end 6 Jan 2027; `whisper-1` ends 26 Feb 2027.
- **Do now:** grep your code and `.env` for `gpt-4o` and `gpt-4.1`, switch, and re-test your prompts.
- Official: https://developers.openai.com/api/docs/deprecations

## 5. Claude Opus 4.5 retires: 22 Jan 2027
- **What:** `claude-opus-4-5-20251101` (and the `claude-opus-4-5` alias) retires on the Claude API. After that, requests return a 404 `not_found_error`. Replacement: `claude-opus-5-5`.
- **Do now:** check Usage → Export in the Claude Console to find which keys still call it, then follow Anthropic's migration guide. Cloud platforms like Amazon Bedrock set their own dates.
- Official: https://platform.claude.com/docs/en/about-claude/model-deprecations

## 6. Let's Encrypt certificates drop to 64 days: 10 Feb 2027
- **What:** the default certificate lifetime goes from 90 to **64 days**, and authorization reuse drops from 30 to 10 days. Valid certificates are not revoked. (Next step: 45 days in 2028.)
- **Do now:** if renewal is automated and your ACME client supports ACME Renewal Info (ARI), you're set. If your cron renews on a fixed day count, change it to renew at about two-thirds of the lifetime. Staging has issued 64-day certs since 14 Oct 2026, so test there.
- Official: https://letsencrypt.org/2026/10/07/64-day-certs.html

## Sources (checked 4 Dec 2026)
- https://developers.google.com/custom-search/v1/overview
- https://docs.railway.com/config-as-code
- https://support.google.com/mail/answer/17101213
- https://developers.openai.com/api/docs/deprecations
- https://platform.claude.com/docs/en/about-claude/model-deprecations
- https://letsencrypt.org/2026/10/07/64-day-certs.html

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
