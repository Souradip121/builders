---
title: "SeedReach, the honest numbers (+ how to join the free beta)"
---

# SeedReach, the honest numbers (+ how to join the free beta)

Checked on the official site and repo on 20 Dec 2026.

## What SeedReach is
"Skip the job boards. Email the founder." SeedReach finds startups hiring for internships and first jobs, then drafts a personal email to the founder in your Gmail. It's for students and early-career job seekers.

## The 3 steps
1. **Find a hiring team.** Every day it checks new software startups (sources include Y Combinator, Hacker News and Product Hunt), reads their sites and looks for open roles.
2. **Get the founder's email.** A founder named on the company site and "a work address backed by evidence". It skips contacts you've already seen.
3. **Make the draft yours.** Claude links one of your projects to the team's work and saves a draft in Gmail through its own Gmail connection; SeedReach doesn't access your mailbox directly. You read, edit and send it yourself.

## The numbers (SeedReach's own tests)
From the README's "How well it works": 30 startups, 5 runs each, means with ranges, dated 18 Nov 2026 (v0.7.0).
- Founder correct: **84%** (82–89%)
- Invented founder: **7.5%** (0–12%)
- Ready to send without edits: **65%** (63–67%)
- The site: "These figures measure draft quality, not replies or job offers."

So roughly 1 draft in 3 needs edits, and now and then a founder name is wrong. Read every draft.

## It never sends
README: "It never sends email. The Gmail client only calls drafts().create, and a test fails if a send call is ever added." Every message waits in your Drafts until you press Send.

## Join the free private beta
- Join with GitHub: https://www.seedreach.space/join?with=github
- Join with Google: https://www.seedreach.space/join?with=google
- Invites go out in small batches (waitlist: https://www.seedreach.space/#waitlist); joining the waitlist doesn't give immediate access.
- Paid plans with more daily leads and live alerts are planned; third-party services may have their own costs.

## Or run it yourself (free, MIT)
https://github.com/Poushali-02/seedreach. Bring your own API keys (Gemini or Anthropic), Python 3.10+, Gmail and a free Google Cloud project.

## Be a good sender
- Double-check the address and the founder's name: a pattern can still be wrong.
- Write only to teams whose work you care about, and keep volume low.
- Fix anything in a draft that isn't true about you.
- If someone asks you not to email again, don't.

## Sources (checked 20 Dec 2026)
- https://www.seedreach.space/
- https://github.com/Poushali-02/seedreach (README, "How well it works")

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
