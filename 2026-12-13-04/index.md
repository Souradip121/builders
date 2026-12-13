---
title: "Your first merged open-source PR by 31 Dec: a 19-day KWoC plan"
---

# Your First Merged Open-Source PR by 31 Dec: A 19-Day KWoC Plan

Kharagpur Winter of Code (KWoC) 2026 by KOSS, IIT Kharagpur, is remote and open to students of any institute. Its rule that matters here: at least one merged PR by mid-evaluations on 31 Dec 2026. Day 1 = 13 Dec.

## Day-by-day plan

**Day 1-2 (13-14 Dec): register + git basics**
- Sign up at kwoc.kossiitkgp.org with "Student Sign-up" (GitHub login), then fill name, email and institute.
- Read the Student's Manual (linked on the homepage).
- Do the First Contributions practice PR; read Pro Git chapters 2-3.

**Day 3-6 (15-18 Dec): pick a project, run it locally**
- Browse kwoc.kossiitkgp.org/projects. Shortlist 1-2 in a language you know.
- Join each project's "Communication Channel" and introduce yourself.
- Fork, clone, follow the README and CONTRIBUTING file until it runs.

**Day 7-12 (19-24 Dec): claim and fix one small issue**
- Filter the repo's Issues by "good first issue" or ask the mentor which issue suits you.
- Comment on the issue and follow the repo's rules for taking it.
- Fix it on a branch, test it, and keep the change small.

**Day 13-19 (25-31 Dec): PR, review, merge**
- Open the PR by Day 13 at the latest. Review takes time.
- Reply to review comments and push fixes to the same branch.
- Make sure the merged PR was opened from the GitHub account you registered with: KWoC only counts merged PRs from that account.

## Git commands
```
git clone https://github.com/YOUR-USERNAME/REPO.git
cd REPO
git remote add upstream https://github.com/ORIGINAL-OWNER/REPO.git
git switch -c fix-issue-123
# edit files, then:
git add .
git commit -m "Fix broken link in setup docs (#123)"
git push -u origin fix-issue-123
```
Fork with the Fork button first. After pushing, open your fork on GitHub, click **Compare & pull request**, and check that the base is the upstream repo's main branch.

## PR description template
```
Fixes #123

What: one-line summary of the change
Why: the problem it solves
How tested: steps or screenshots
Notes: anything the reviewer should check
```

## Tips for getting reviewed
- Use the same GitHub account you registered with, and don't rename it. KWoC counts only merged PRs from that account.
- One issue per PR. Small diffs get reviewed faster.
- Ask clear questions in the project channel. If a mentor doesn't reply, KWoC says to email them, and after 3 days to write to contact@kossiitkgp.org.
- Don't open AI-generated spam PRs or drive-by "fix typo" floods. Maintainers close them, and they hurt your name. Understand every line you submit.

After 31 Dec, end-evaluation (15 Jan 2027) needs at least one more merged PR plus a public blog post about your work. Do both to earn the certificate.

## Sources (checked 12 Dec 2026)
- KWoC home, FAQ and timeline: https://kwoc.kossiitkgp.org (also /faq, /timeline)
- KWoC projects: https://kwoc.kossiitkgp.org/projects
- KWoC Student's Manual: https://drive.google.com/file/d/1DrU_dwahTulN2KepJKKE3fx1PX9KAh98/view
- First Contributions: https://github.com/firstcontributions/first-contributions
- GitHub Docs, Fork a repository: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo
- GitHub Docs, Creating a pull request from a fork: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork
- GitHub Docs, labels and "good first issue": https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/encouraging-helpful-contributions-to-your-project-with-labels
- Good First Issue: https://goodfirstissue.dev
- Pro Git (free): https://git-scm.com/book/en/v2

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
