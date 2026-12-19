---
title: "Email the founder, not the form: what a good note has (+ SeedReach beta)"
---

# Email the founder, not the form: what a good note has (+ SeedReach beta)

Checked on the official site and repo on 19 Dec 2026.

## Why the founder
At a small software startup the founder is often the person hiring. A short, specific note can get read where a form gets lost. SeedReach's own line: "Skip the job boards. Email the founder."

## What a good note has
From the site's "Give them a reason to reply" section: "Start with a question about their product. Then show where your work fits."
1. **Open with a question about their product.** Something only a real user would ask.
2. **One project of yours** that touches their problem, in two lines.
3. **One ask:** e.g. "Would you be open to a backend intern this summer?"
4. **Short:** the SeedReach README's template is "about 100–130 words: opener, who you are, one project, one ask, two links and your resume". The subject line is "never job-ad wording".

The example on the slides is the site's own; it's labelled "Illustrative examples with fictional founders and companies."

## How SeedReach helps
1. **Find a hiring team.** Every day it checks new software startups (sources include Y Combinator, Hacker News and Product Hunt), reads their sites and looks for open roles.
2. **Get the founder's email.** A founder named on the company site and "a work address backed by evidence". "A pattern can still be wrong, so double-check the address before sending." It skips contacts you've already seen.
3. **Make the draft yours.** Claude saves a draft in Gmail through its own Gmail connection; SeedReach doesn't access your mailbox directly. "Read it, edit it, and press Send yourself." **It never sends anything.**

SeedReach's internal tests (30 hand-checked startups, five runs): correct founder 84% of the time; about 65% of drafts needed no edits. "These figures measure draft quality, not replies or job offers."

## Join the free private beta
- Join with GitHub: https://www.seedreach.space/join?with=github
- Join with Google: https://www.seedreach.space/join?with=google
- Invites go out in small batches (waitlist: https://www.seedreach.space/#waitlist); joining the waitlist doesn't give immediate access.
- It "only reads your name, email and GitHub username if applicable. Nothing gets posted." Paid plans with more daily leads and live alerts are planned; third-party services may have their own costs.

## Or run it yourself (free, MIT)
https://github.com/Poushali-02/seedreach. Bring your own API keys (Gemini or Anthropic), Python 3.10+, Gmail and a free Google Cloud project. There is no code path that sends mail. You can schedule runs with GitHub Actions (keep the runner repo private).

## Be a good sender
- Write only to teams whose work you care about, and keep volume low.
- Fix anything in a draft that isn't true about you.
- If someone asks you not to email again, don't.

## Sources (checked 19 Dec 2026)
- https://www.seedreach.space/
- https://github.com/Poushali-02/seedreach (README, commit 339b55b)

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
