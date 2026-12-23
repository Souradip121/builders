---
title: "Run SeedReach yourself for free (+ the free beta)"
---

# Run SeedReach yourself for free (+ the free beta)

Checked on the official site and the GitHub README on 23 Dec 2026. Pages change, so open each link before you rely on it.

## What SeedReach is
"Skip the job boards. Email the founder." SeedReach finds startups hiring for internships and first jobs, then drafts a personal email to the founder in your Gmail. **It drafts. You hit send.** It never sends anything itself. The repo has a test that fails if a send call is ever added.

## Option 1: the free private beta (no setup)
- SeedReach for Claude: you add it as a connector in Claude, and Claude uses its own Gmail connection to save the draft. SeedReach doesn't access your mailbox directly.
- It's free during the private beta, and spots open in small batches. Joining the waitlist doesn't give you access straight away.
- Join with GitHub: https://www.seedreach.space/join?with=github
- Join with Google: https://www.seedreach.space/join?with=google
- Waitlist: https://www.seedreach.space/#waitlist

## Option 2: run the open-source engine yourself
- Repo: https://github.com/Poushali-02/seedreach. MIT licence, and you bring your own API keys. The README calls it early (v0.10).
- **You need:** Python 3.10 or newer, a Gmail account, a free Google Cloud project for Gmail access, and an LLM key. Gemini is the default and has a free tier (key from https://aistudio.google.com/apikey). Anthropic also works, with prepaid credits.

### Setup (the README's 4 steps)
1. Clone the repo, create a virtual environment (`python -m venv .venv`), activate it and run `pip install -r requirements.txt`.
2. Copy `profile.example.json` to `profile.json` and fill it in. Name, intro, role pitch, experience and stack are required.
3. Copy `.env.example` to `.env` and set `GEMINI_API_KEY`, or set `LLM_PROVIDER=anthropic` and `ANTHROPIC_API_KEY`.
4. In Google Cloud: create a project, enable the Gmail API, set the OAuth consent screen to External, add yourself as a test user, add the `gmail.compose` scope, create a Desktop client and save its JSON as `credentials.json`.

Then do a dry run (`python main.py run --limit 10 --dry-run`), and after that a real one (`python main.py run --limit 5`). On the first real run a browser opens so you can give consent.

### Every morning on GitHub Actions
- The template runs daily at 03:30 UTC (09:00 IST). It checks for replies every 2 hours during the day.
- The README estimates about 400 of the 2,000 free Actions minutes a month for a private repo.
- **The runner repo must be private:** its logs and database contain founder email addresses.
- Secrets: `GMAIL_TOKEN`, `GMAIL_CREDENTIALS`, `PROFILE_JSON` and `GEMINI_API_KEY` (or `ANTHROPIC_API_KEY`).
- Publish your Google app first. A token from an app still in Testing mode expires after 7 days.
- Optional address-finder keys (Hunter, Apollo, etc.) have their own free limits or costs.

## How well it works (the README's own tests)
On 30 real startups checked by hand, 5 runs:
- founder named correctly: 84% (82–89%)
- drafts ready to send: 65% (63–67%)
- invented founder: 7.5% (0–12%)

These measure draft quality, not replies or job offers. The eval code is in `evals/`. The dataset isn't in the repo, because it holds real founder names.

## Use it responsibly
- Read every draft and double-check the address before you send. A pattern can still be wrong.
- Send one thoughtful email per company, and at most one follow-up.
- SeedReach won't get you an internship by itself. A clear note about their product and one project of yours that fits it is what gets replies.

## Sources (checked 23 Dec 2026)
- https://www.seedreach.space/
- https://github.com/Poushali-02/seedreach (README, LICENSE, examples/github-actions-runner.yml, evals/)

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
