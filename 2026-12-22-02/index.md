---
title: "SeedReach: built not to spam (+ how to join the free beta)"
---

# SeedReach: built not to spam (+ how to join the free beta)

Checked on the official site and the GitHub README on 21 Dec 2026.

## What SeedReach is
"Skip the job boards. Email the founder." SeedReach finds startups hiring for internships and first jobs, then drafts a personal email to the founder in your Gmail. It's for students and early-career job seekers.

## The 3 steps (from the site)
1. **Find a hiring team.** Every day it checks new software startups, reads their sites and looks for open roles on their job boards.
2. **Get the founder's email.** A founder named on the company site and "a work address backed by evidence". It skips contacts you've already seen.
3. **Make the draft yours.** Claude connects one of your projects to the team's work and saves a draft in Gmail. "Read it, edit it, and press Send yourself."

## The anti-spam rules (README)
- **It never sends.** "The Gmail client only calls drafts().create, and a test fails if a send call is ever added." The site's FAQ: "Will it ever send email for me? No."
- **One company, one draft.** One row per company domain plus a unique index on drafted emails: "Drafted and skipped companies are never processed again." (If you run your own copy in two places, keep one database, or the copies can drift apart.)
- **Real names only.** "Founder names are only taken if the site states them" (About and Team pages too). For YC companies whose site names no founder, the founders on the company's YC page are used.
- **No guessed addresses.** A bare {first}@domain guess is not drafted by default, and support inboxes are never drafted to. "A pattern can still be wrong, so double-check the address before sending."
- **Follow-ups are drafts too.** One follow-up per company after 7 days with no reply, saved as a draft you send yourself. The beta includes reply and follow-up tracking.

## How good are the drafts?
SeedReach's own test on 30 hand-checked startups: the right founder 84% of the time (average of five runs), and about 65% of drafts needed no edits. "These figures measure draft quality, not replies or job offers."

## Join the free private beta
- Join with GitHub: https://www.seedreach.space/join?with=github
- Join with Google: https://www.seedreach.space/join?with=google
- Invites go out in small batches (waitlist: https://www.seedreach.space/#waitlist).
- Signup only reads your name, email and GitHub username if applicable. Nothing gets posted.

## Or run it yourself (free, MIT)
https://github.com/Poushali-02/seedreach. Bring your own API keys (Gemini or Anthropic), Python 3.10+, Gmail and a free Google Cloud project.

## Be a good sender
- Read every draft and fix anything that isn't true about you.
- Write only to teams whose work you care about, and keep volume low.
- If someone asks you not to email again, don't.

## Sources (checked 21 Dec 2026)
- https://www.seedreach.space/
- https://github.com/Poushali-02/seedreach (README)

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
