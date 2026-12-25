---
title: "How to start SeedReach free today (4 steps, no coding)"
---

# How to start SeedReach free today (4 steps, no coding)

Checked on seedreach.space, its docs and llms.txt on 25 Dec 2026. Pages change, so open each link before you rely on it.

## What it is
"Skip the job boards. Email the founder." SeedReach finds startups hiring for internships and first jobs (from Y Combinator, Hacker News and Product Hunt), finds a founder's work email, and drafts a personal email in your Gmail. **It drafts. You hit send.** In the docs' words: "It never sends email: your AI saves a draft in Gmail, and you send it yourself."

## The free plan
The site says it's "Now open to everyone". Free, no card needed:
- Up to 3 startup leads a day, with founder contacts (fewer on a busy day; new startups are added every morning, India time)
- Gmail drafts tailored to your profile
- Reply and follow-up tracking

Paid plans with more daily leads and live alerts are "coming later", and you're never charged without choosing a plan.

## The 4 steps
1. **Sign up** with GitHub (https://www.seedreach.space/join?with=github) or Google (https://www.seedreach.space/join?with=google). SeedReach only reads your name, email and GitHub username (if you use GitHub). Nothing gets posted.
2. **Add the connector in Claude.** Open claude.ai → Settings → Connectors → Add custom connector. Name it SeedReach and paste `https://seedreach.fastmcp.app/mcp`. Click Connect and sign in with the same Google or GitHub account you used on the site.
3. **Connect Gmail in Claude** too, so drafts can be saved there. SeedReach doesn't access your mailbox directly.
4. **Ask:** "Get my SeedReach leads and draft the emails." If you don't have a profile yet, your AI helps you write one first: who you are, what you've built, the role you want.

Using Antigravity or VS Code instead of Claude? The docs have the config for both: https://www.seedreach.space/docs

## The numbers (and what they don't mean)
SeedReach's own tests on 30 hand-checked startups: it named the right founder 84% of the time on average across five runs, and about 65% of drafts needed no edits. These figures measure draft quality, not replies or job offers.

## Or run it yourself
The engine is open source (MIT): https://github.com/Poushali-02/seedreach. It's free if you bring your own API keys (Gemini by default, or Anthropic), with Python 3.10+, Gmail and a free Google Cloud project. A test fails if a send call is ever added to the code.

## Use it responsibly
- Read every draft and double-check the address. A pattern can still be wrong.
- Keep it to a few relevant startups a day. Quality beats volume.
- If someone says no or asks you to stop, stop.
- No tool can promise an internship or a reply.

## Sources (checked 25 Dec 2026)
- https://www.seedreach.space/
- https://www.seedreach.space/docs
- https://www.seedreach.space/llms.txt
- https://github.com/Poushali-02/seedreach

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
