---
title: "Free AI APIs for student projects (no card), checked 15 Dec 2026"
---

# Free AI APIs for student projects (no card), checked 15 Dec 2026

## Still free
### 1. Google Gemini API (free tier)
- New accounts start on the Free Tier. You only link a billing account to move to the Paid Tier (https://aistudio.google.com/docs/billing).
- Free of charge on the free tier: Gemini Flash and Flash-Lite models (e.g. 3.8 Flash, 3.6 Flash, 3.5 Flash-Lite) plus Live, TTS and Transcribe models. Pro and image models are not free. https://aistudio.google.com/docs/pricing
- Rate limits are shown in Google AI Studio, not on the docs page.
- **Privacy catch:** on the free tier, Google's pricing page says your data is "Used to improve our products". Don't send private user data.
- Setup: open Google AI Studio → Get API key → put it in a `.env` file → never commit it.

### 2. OpenRouter free models
- Models with `:free` in their name cost nothing. Limits: 20 requests a minute and 50 a day; 1,000 a day once you've bought at least 10 credits. https://openrouter.ai/docs/api-reference/limits
- One OpenAI-compatible API for many models, so you can compare them quickly.

### 3. Cloudflare Workers AI
- "10,000 Neurons per day at no charge", included in Workers Free. https://developers.cloudflare.com/workers-ai/platform/pricing/
- Best when your app already runs on Cloudflare Workers.

## Changed: don't rely on these
- **GitHub Models:** "As of July 30, 2026, GitHub Models has been fully retired."
- **Hugging Face Inference Providers:** free users get no monthly credits (PRO gets $2.00/month). https://huggingface.co/docs/inference-providers/pricing
- **Mistral:** the free mode has no API usage; calls fail until you enable pay-as-you-go. https://docs.mistral.ai/deployment/laplateforme/tier/
- **Cerebras:** a $5 trial that needs a verified payment method and expires after 30 days. https://inference-docs.cerebras.ai/support/rate-limits

## Rules for free tiers
1. Keep keys in `.env` and add it to `.gitignore` before your first commit.
2. Cache responses while you develop, so you don't burn the daily limit.
3. Put a fallback model in your code for when one limit runs out.

## Sources (checked 15 Dec 2026)
All links above.

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
