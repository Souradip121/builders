---
title: "SeedReach: what one morning run looks like (and how to set it up)"
---

# SeedReach: what one run looks like (and how to set it up)

Checked on the official site and repo on 17 Dec 2026.

## What SeedReach is
"Skip the job boards. Email the founder." SeedReach finds startups hiring for internships and first jobs, then drafts a personal email to the founder in your Gmail. It works with Claude + Gmail. **It only drafts: you read it, edit it and press Send yourself.**

It's built for students and early-career job seekers. Support for freelancers and agencies is planned.

## How one run works
1. **Find a hiring team.** SeedReach picks up startups from Y Combinator, Hacker News and Product Hunt and keeps the ones hiring for internships and first jobs.
2. **Get the founder's email.** Each lead comes with a work address backed by evidence. A pattern can still be wrong, so **double-check the address before sending**. (In the open-source engine, a bare first-name@domain guess isn't drafted by default.)
3. **Make the draft yours.** Add SeedReach as a connector in Claude and sign in. Claude writes a personal email from your profile and saves it through its own Gmail connection. SeedReach doesn't access your mailbox directly.
4. **No double emails.** It skips contacts you've already seen, and the beta tracks replies and follow-ups.

## The numbers (SeedReach's own measurements)
- **84%**: founder named correctly on 30 hand-checked startups, on average across five runs.
- **About 65%** of drafts needed no edits.
- In their words: "These figures measure draft quality, not replies or job offers."

## Join the free private beta
- Join with GitHub: https://www.seedreach.space/join?with=github
- Join with Google: https://www.seedreach.space/join?with=google
- Spots open in small batches (waitlist: https://www.seedreach.space/#waitlist). It only reads your name, email and GitHub username if applicable. Nothing gets posted.
- Paid plans with more daily leads and live alerts are planned. Third-party services may have their own costs.

## Or run it yourself (free, MIT)
The engine is open source: https://github.com/Poushali-02/seedreach. Bring your own API keys. You need Python 3.10+, a Gmail account, a free Google Cloud project and a Gemini (default) or Anthropic key. The Gmail client only calls `drafts().create`, and a test fails if a send call is ever added. You can run it on GitHub Actions (keep the runner repo private).

## Use it responsibly
- Read every draft before you send it. Fix anything that isn't true about you.
- Double-check the founder's address.
- Write only to startups whose work you actually care about, and keep volume low.
- If someone asks you not to email again, don't.

## Sources (checked 17 Dec 2026)
- https://www.seedreach.space/
- https://github.com/Poushali-02/seedreach

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
