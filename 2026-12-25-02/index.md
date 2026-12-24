---
title: "SeedReach vs a scheduled prompt: what it adds + how to start free"
---

# SeedReach vs a scheduled prompt: what it adds + how to start free

Checked on seedreach.space, its docs and llms.txt on 24 Dec 2026. Pages change, so open each link before you rely on it.

## What SeedReach is
"Skip the job boards. Email the founder." SeedReach finds software startups hiring for internships and first jobs, finds a founder's work email, and writes a personal email. **It drafts. You hit send.** Your AI (for example Claude) saves the draft in your Gmail through its own Gmail connection. SeedReach never sends email and never reads your mailbox.

## Why not just a scheduled prompt?
| | A scheduled prompt | SeedReach |
|---|---|---|
| Memory | Starts from zero each day | Skips contacts you've already seen; tracks each lead (new, drafted, sent, replied, interview, won, lost, skipped) |
| Follow-ups | None | `get_followups` lists sent emails with no reply recorded |
| Addresses | Often guessed | A founder named on the company's own site + a published work address or the site's own email pattern, with how far to trust it |
| Bounces | Repeats the mistake | `report_bounce` blocks a bounced address for every SeedReach user |
| Quality | Unmeasured | Internal tests on 30 hand-checked startups, 5 runs: right founder 84% on average; about 65% of drafts needed no edits |
| Pile-ups | Everyone emails the same founders | Each founder hears from only a few SeedReach users |

The 84% and 65% figures measure draft quality, **not replies or job offers**. A pattern-based address can still be wrong, so always check the recipient before you send.

## Start free (no coding)
The site says it's now open to everyone. The free plan gives **up to 3 new leads a day** (fewer on a busy day; new startups are added every morning, India time), each with a founder contact and a draft. Paid plans with more leads are planned, and you're never charged without choosing one.

1. Sign up with GitHub (https://www.seedreach.space/join?with=github) or Google (https://www.seedreach.space/join?with=google).
2. In claude.ai: Settings → Connectors → Add custom connector. Name it SeedReach and paste `https://seedreach.fastmcp.app/mcp`. Click Connect and sign in with the same account.
3. Connect Gmail in Claude too, so drafts can be saved.
4. Ask: "Get my SeedReach leads and draft the emails." If you have no profile yet, it helps you write one first (the role you want and what you've built).

The docs also show setup for Antigravity and VS Code: https://www.seedreach.space/docs

## Or run it yourself
The open-source engine is MIT-licensed: a Python command-line tool, your own API keys, and optional daily runs on GitHub Actions (keep that repo private). https://github.com/Poushali-02/seedreach

## Use it responsibly
- Read every draft and edit it so it sounds like you.
- Double-check the address before sending.
- One short, specific email per company. Follow up once at most.
- Startup sources: Y Combinator, Hacker News and Product Hunt. Example emails on the site are illustrative, with fictional founders.

## Sources (checked 24 Dec 2026)
- https://www.seedreach.space/
- https://www.seedreach.space/docs
- https://www.seedreach.space/llms.txt
- https://github.com/Poushali-02/seedreach

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
