---
title: "Make 3D films with Claude: the cpp-3d-styles playbook"
---

# Make 3D films with Claude: the cpp-3d-styles playbook

**cpp-3d-styles** is a free, open-source library of **630 3D film styles**. Each style comes with a six-second film, a short recipe for the look and the C++ that made it. A coding agent (Claude Code, or any agent that can run code) reads the library, adapts one style's C++ to your story, renders every frame and gives you an MP4 plus code you can edit.

- Repo: https://github.com/petergpt/cpp-3d-styles
- Browse all 630 styles: https://cpp-3d-styles.petergostev.chatgpt.site/
- Licence: MIT (code, viewer, skill, recipes and original films). Keep the copyright notice when you share copies.

## Styles worth starting with
| No. | Style | What its film shows |
|---|---|---|
| 503 | Wet streets at night | A red tram sweeps its headlamp across a flooded crossing |
| 113 | Bauhaus | A dancer leaps off a blue stair and pulls a red sun round |
| 4 | Thumbprint clay | A marsh toad sneezes the seeds off a dandelion |
| 234 | Voxel art animation | A postal van rounds a rooftop spiral with a pigeon on board |
| 279 | Japanese origami | A paper fox courier springs off a buckling roof |
| 305 | Ukiyo-e woodblock printing | A boatman catches an umbrella as his ferry clears a bridge |

## How to make your first film (about 15 minutes of your time)
1. Install Claude Code (https://claude.com/claude-code) or open any coding agent that can run commands.
2. Paste this prompt, swapping in your own story:

```
Open https://github.com/petergpt/cpp-3d-styles
Read AGENTS.md and follow the Code to Video (C++) skill.
Make a 12-second film: <your story, 2-3 sentences>.
Suggest up to three styles and recommend one. Once I choose,
adapt its C++ to this story, render and review the film,
then give me the MP4 and editable C++.
```
3. Already know the look you want? Open the style viewer, click **Copy recipe** on a clip and paste it into the prompt instead of asking for suggestions.
4. Change one thing at a time ("make the tram arrive 1 second later") and re-render. Because the scene is code, everything else in the shot stays the same.

## Project ideas for students
- A 10-second intro for your hackathon demo video
- An animated logo reveal for your college club
- A looping background for your portfolio site
- Explain one DSA idea (a queue, a stack) with a tiny 3D scene

## Sources (checked 14 Dec 2026)
- https://github.com/petergpt/cpp-3d-styles (README: 630 styles, six-second films, recipes, C++, MIT licence)
- https://cpp-3d-styles.petergostev.chatgpt.site/

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
