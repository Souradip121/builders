---
title: "Viral website prompts, Part 1: 4 prompts + what Claude built"
---

# Viral website prompts, Part 1: 4 prompts + what Claude built

Each prompt below makes Claude build a complete landing page as **one HTML file** (HTML + CSS, no framework, no images). The screenshots in the post are what Claude built from these exact prompts on 15 Dec 2026. The names, numbers and quotes inside the demo pages are placeholders: replace them with your own project's real details.

Works in Claude (claude.ai, the free plan included) or any coding assistant. Ask for the result as a single `index.html` file.

## Prompt 01: gradient-mesh SaaS hero
> Build a single-file landing page (HTML + CSS only) for a student app called TeamUp that finds hackathon teammates. Dark background with a blurred gradient mesh in violet, cyan and pink. Centred hero: a pill badge, a huge tight-tracked headline with a gradient on two words, one line of subtext, an email box with a white button. Below: 3 glass cards with icon, title, one line. Make it feel like an Awwwards site.

## Prompt 02: neo-brutalist portfolio
> Build my developer portfolio as one HTML file in neo-brutalist style: cream background, thick black borders, hard black drop shadows, flat yellow, mint, blue and pink blocks. Left: a big yellow hero card with my year, a giant 3-line headline and my stack as tags. Right: 3 stacked project cards with an arrow each.

## Prompt 03: bento-grid app page
> Build a landing page for a student productivity app called Studyflow as one HTML file. Off-white background, a big headline whose second half is grey. Under it, a bento grid: one large black tile with a bar chart of focus hours, two small pastel stat tiles, one wide pastel testimonial tile. Rounded corners, lots of space, Apple-like calm.

## Prompt 04: retro CRT terminal page for a CLI
> Build a landing page for an open-source CLI called deadline as one HTML file. Black background, green phosphor text, faint CRT scanlines, the name as ASCII art with a glow, a one-line pitch, a fake terminal window showing 3 commands with output and a blinking cursor, and two buttons: install and star on GitHub.

## 3 follow-ups that level it up
1. **Swap the copy:** "Replace every placeholder with this: <your project name, 3 real features, real numbers>. Keep the design."
2. **Add motion:** "Add subtle scroll-in and hover animations using CSS only. Respect prefers-reduced-motion."
3. **Make it responsive:** "Make it look right at 375 px wide: stack the cards and shrink the headline."

## Ship it free with GitHub Pages
1. Create a public repo and add your file as `index.html`.
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch**, pick `main` and `/ (root)`, save.
3. Your page goes live at `https://<username>.github.io/<repo>/` in a minute or two.

Docs: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Tips
- Name a style in the prompt ("neo-brutalist", "bento grid", "glassmorphism", "CRT terminal"): it does most of the work.
- Describe the layout top to bottom, the way you'd sketch it.
- Never put real API keys or personal data into a demo page.

## Sources (checked 15 Dec 2026)
- GitHub Pages quickstart: https://docs.github.com/en/pages/quickstart
- Claude: https://claude.ai

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
