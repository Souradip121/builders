---
title: "The README checklist: 6 things that get a repo starred"
---

# The README checklist: 6 things that get a repo starred

Your README is your project's landing page. A recruiter, a senior or a stranger on GitHub decides in seconds whether to star, try or close the tab. Here are the 6 sections to add, each with the free, official how-to (checked 2 Dec 2026).

**Real example:** llm.asm (https://github.com/alesha-pro/llm.asm), one of this week's rising repos at 4.8k stars on 2 Dec 2026, opens with a bold one-line pitch, a row of section links, screenshots under "Proof", a Quick Start, a Contributing section that points to CONTRIBUTING.md, and an MIT license. No badges, no hosted demo: the basics carried it.

## 1. One-liner + a screenshot or GIF
- Line 1: what it does and who it's for, in one sentence.
- Right below: one screenshot or short GIF of it working. Save it in the repo (e.g. `docs/demo.png`) and embed it with `![demo](docs/demo.png)`.

## 2. Quick start
- Prerequisites with versions, then clone, install and run, each as a copy-paste code block.
- Test it: a friend should get it running without messaging you.

## 3. Badges (shields.io)
- https://shields.io makes small status badges: dynamic ones for hundreds of services and static ones with your own text. The project is donation-supported.
- Stars badge pattern: `https://img.shields.io/github/stars/<owner>/<repo>`. Keep it to 3 or 4 (build, license, version, stars).

## 4. A live demo link
- **GitHub Pages** (https://docs.github.com/en/pages): project sites live at `<owner>.github.io/<repo>`. On GitHub Free the repo must be public. Limits: published site up to 1 GB, soft bandwidth limit of 100 GB a month. Setup: Settings > Pages > choose a publishing source.
- **Vercel** (https://vercel.com/pricing): the Hobby plan is $0/month (Pro is $20/month per developer seat). Good for Next.js/React apps.
- Put the link in line 2 of the README and in the repo's About box.

## 5. A license
- https://choosealicense.com: MIT is short and permits nearly any use, including closed-source copies; GPLv3 also permits nearly any use but doesn't allow closed-source distribution.
- Without a license, default copyright applies: people can view and fork on GitHub but have no permission to use, modify or share your code (https://choosealicense.com/no-permission/).
- Add a `LICENSE` file in the repo root.

## 6. Contributing + good first issues
- Add `CONTRIBUTING.md` in the root, `docs/` or `.github/`. GitHub shows a link to it when someone opens an issue or pull request.
- Label easy issues `good first issue`: GitHub uses it to surface approachable issues to new contributors.

## Bonus: the two things people see before the README
- **Social preview image** (Settings > Social preview > Edit): PNG, JPG or GIF under 1 MB, at least 640×320 px, best at 1280×640 px. This is the card shown when your repo link is shared.
- **Profile README**: create a public repo named exactly like your username with a non-empty `README.md` in the root, and it appears on your GitHub profile. Pin your best repo there.

## Sources (checked 2 Dec 2026)
- https://github.com/alesha-pro/llm.asm
- https://shields.io/
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- https://vercel.com/pricing
- https://choosealicense.com/
- https://choosealicense.com/no-permission/
- https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/setting-guidelines-for-repository-contributors
- https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/encouraging-helpful-contributions-to-your-project-with-labels
- https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview
- https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
