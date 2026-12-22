---
title: "Where SeedReach finds startups (+ how to join the free beta)"
---

# Where SeedReach finds startups (+ how to join the free beta)

Checked on the official site and the GitHub README on 22 Dec 2026.

## What SeedReach is
"Skip the job boards. Email the founder." SeedReach finds startups hiring for internships and first jobs, then drafts a personal email to the founder in your Gmail. It's for students and early-career job seekers. **It drafts. You hit send.** It never sends anything for you.

## The sources
The site says it discovers startups from Y Combinator, Hacker News and Product Hunt, and that "every day, SeedReach checks new software startups". The open-source README gives the detail:
- **Y Combinator:** companies marked as hiring, active and small (25 people or fewer).
- **Launch HN:** launches from the last 120 days.
- **Ask HN: Who is hiring?:** the latest two threads, remote roles only.
- **Product Hunt:** best effort.
- **Funding news:** TechCrunch (startups), Inc42, Entrackr and Startup Chronicle, articles from the last 30 days.
- **Manual:** in the self-hosted version you can add your own URLs or a CSV.

## The filters
- **Software startups.** A company is skipped if it clearly doesn't sell software.
- **Early stage.** It skips companies clearly past early stage: public companies, Series C or later, or hundreds of employees.
- **A real founder.** Founder names are only taken if the company's site states them (for YC companies, the founders on their YC page).
- **A real address.** A work address backed by evidence. A bare firstname@domain guess isn't drafted by default, and support inboxes are never drafted to. "A pattern can still be wrong, so double-check the address before sending."
- **Never twice.** "Drafted and skipped companies are never processed again."
- **Open internships.** If the company links a public Greenhouse, Lever or Ashby job board and an engineering, AI or data internship is open, the draft names it. Postings older than 60 days aren't named. An open posting isn't required: many early teams hire before they post.

## How good are the drafts?
SeedReach's own test on 30 hand-checked startups: the right founder 84% of the time (average of five runs), and about 65% of drafts needed no edits. "These figures measure draft quality, not replies or job offers."

## Join the free private beta
- Join with GitHub: https://www.seedreach.space/join?with=github
- Join with Google: https://www.seedreach.space/join?with=google
- Invites go out in small batches (waitlist: https://www.seedreach.space/#waitlist). Joining the waitlist doesn't give immediate access.
- Signup only reads your name, email and GitHub username if applicable. Nothing gets posted.

## Or run it yourself (free, MIT)
https://github.com/Poushali-02/seedreach. Bring your own API keys (Gemini or Anthropic), Python 3.10+, Gmail and a free Google Cloud project. The GitHub Actions template runs daily; keep the runner repo private.

## Be a good sender
- Read every draft and fix anything that isn't true about you.
- Write only to teams whose work you care about, and keep volume low.
- If someone asks you not to email again, don't.

## Sources (checked 22 Dec 2026)
- https://www.seedreach.space/
- https://github.com/Poushali-02/seedreach (README)

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
