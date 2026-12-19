---
title: "SeedReach in 3 steps (and how to join the free beta)"
---

# SeedReach in 3 steps (and how to join the free beta)

Checked on the official site and repo on 19 Dec 2026.

## What it is
"Skip the job boards. Email the founder." SeedReach finds startups hiring for internships and first jobs, then drafts a personal email to the founder in your Gmail. It works with Claude + Gmail and is built for students and early-career job seekers. **It only drafts: you read it, edit it and press Send yourself.**

## The 3 steps
1. **Find a hiring team.** Every day SeedReach checks new software startups (sources include Y Combinator, Hacker News and Product Hunt), reads their sites and looks for open roles on their job boards.
2. **Get the founder's email.** It looks for a founder named on the company site and a work address backed by evidence. A pattern can still be wrong, so **double-check the address before sending**. It skips contacts you've already seen.
3. **Make the draft yours.** Add SeedReach as a connector in Claude, sign in with Google or GitHub, and tell it the role you want and a few things you've built. Claude connects one of your projects to the team's work and saves a draft in Gmail through its own Gmail connection. SeedReach doesn't access your mailbox directly.

## The numbers (SeedReach's internal tests)
- On 30 hand-checked startups it named the correct founder **84%** of the time, on average across five runs.
- **About 65%** of drafts needed no edits.
- "These figures measure draft quality, not replies or job offers. Always review the details."

## Join the free private beta
- Join with GitHub: https://www.seedreach.space/join?with=github
- Join with Google: https://www.seedreach.space/join?with=google
- People are invited in small batches (waitlist: https://www.seedreach.space/#waitlist). Joining the waitlist doesn't give immediate access; use the same Google or GitHub account when your spot opens.
- It only reads your name, email and GitHub username if applicable. Nothing gets posted. The beta includes reply and follow-up tracking.
- Paid plans with more daily leads and live alerts are planned. Third-party services may have their own costs.

## Or run it yourself (free, MIT)
https://github.com/Poushali-02/seedreach. Bring your own API keys: Python 3.10+, Gmail, a free Google Cloud project and a Gemini (default) or Anthropic key. The Gmail client only calls `drafts().create`. You can schedule runs with GitHub Actions (keep the runner repo private).

## Write a good one
- Start with a question about their product. Then show where your work fits.
- Read every draft and fix anything that isn't true about you.
- Write only to teams whose work you care about, and keep volume low. If someone asks you not to email again, don't.

## Sources (checked 19 Dec 2026)
- https://www.seedreach.space/
- https://github.com/Poushali-02/seedreach

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
