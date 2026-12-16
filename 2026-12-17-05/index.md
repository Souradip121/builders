---
title: "SeedReach: applying to startups on autopilot (it drafts, you send)"
---

# SeedReach: applying to startups on autopilot (it drafts, you send)

Checked on the official site and repo on 16 Dec 2026.

## What SeedReach is
SeedReach is an MCP server for Claude with an open-source engine. Its tagline: "Your AI finds startup founders worth writing to. And drafts the email. You send." Each morning it brings early-stage startups that are hiring, a founder address it trusts and a specific question about their work, and your AI saves the draft in your Gmail. **Nothing is ever sent without you.**

It's built for students and job seekers looking for internships and first roles at early-stage startups.

## How it works (3 steps)
1. **Startups, researched once.** A daily job picks up new companies (from Y Combinator, Hacker News, Launch HN and Product Hunt), reads each site, checks job boards for open internships and keeps only small software startups with a founder address it can trust.
2. **Your AI writes as you.** Add SeedReach as a connector in Claude and sign in. Each lead arrives with an email written from your profile: a question about their work, one paragraph about you, your ask, your links.
3. **Drafts only. You send.** Your AI saves drafts through its own Gmail connection; SeedReach never touches your mailbox. It checks your sent mail first so nobody gets two emails, and keeps track of replies and follow-ups.

## The numbers (SeedReach's own measurements)
- **84%**: founder named correctly, on 30 hand-checked startups (mean of 5 runs).
- **~65%** of drafts ready to send without edits, on the same set.
- **0** replies to guessed addresses in their own outreach, so SeedReach never uses guessed addresses.

## Join the free private beta
- Join with GitHub: https://www.seedreach.space/join?with=github
- Join with Google: https://www.seedreach.space/join?with=google
- Spots open in small batches; the account you join with is let in when a spot opens. It only reads your name, email and GitHub username, and nothing is posted anywhere.
- The beta is free: a daily number of leads per person, emails written from your profile, replies and follow-ups tracked. Paid plans are "coming soon" (waitlist: https://www.seedreach.space/#waitlist).

## Or run it yourself (free forever)
The engine is open source under the MIT licence: https://github.com/Poushali-02/seedreach. Run it with your own keys and draft on a schedule from GitHub Actions. The self-hosted CLI needs Python 3.10+, a Gmail account, a free Google Cloud project and a Gemini (free tier available) or Anthropic API key. Its Gmail client only creates drafts, and a test fails if a send call is ever added.

## Use it responsibly
- Read every draft before you send it. Fix anything that isn't true about you.
- Keep volume low and relevant: write only to startups whose work you actually care about.
- If someone asks you not to email again, don't.

## Sources (checked 16 Dec 2026)
- https://www.seedreach.space/
- https://github.com/Poushali-02/seedreach

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
