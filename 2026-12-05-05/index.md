---
title: "5 things to nerd out on this week (part 2)"
---

# 5 things to nerd out on this week (part 2)

Five free, open things to try this weekend, picked from this week's GitHub and Hacker News trends. Every page was checked on 4 Dec 2026. Star counts are approximate and change daily.

## 1. Advent of Code 2026
https://adventofcode.com/2026
- **What:** daily programming puzzles in December. Use any programming language; the About page says you don't need a CS background, just basic programming.
- **When:** puzzles unlock every day at midnight EST (UTC-5), which is **10:30 AM IST**, ending mid-December. Days 1-4 were already open on 4 Dec.
- **Rules worth knowing:** the global leaderboard has been removed (private leaderboards remain), and the FAQ answers "Should I use AI to solve Advent of Code puzzles?" with "No".
- **Try in 10 min:** log in, open Day 1, solve part 1 in the language you're learning.

## 2. llm.asm: an LLM in pure assembly
https://github.com/alesha-pro/llm.asm (MIT, about 5.7k stars on 4 Dec 2026)
- **What:** Qwen3-0.6B inference, a bootable bare-metal OS and a from-scratch Mini-GPT trainer written in x86-64 NASM assembly, with no libc.
- **Needs:** Linux, nasm, GNU binutils, an x86-64 CPU with AVX2/FMA/F16C (an `AVX1=1` build exists for older CPUs). You export the model weights yourself with the repo's Python script.
- **Try in 10 min:** `git clone` it and read the phase 01 source to see a transformer's matmuls written by hand. Don't write its ISO to a USB stick unless you know which drive is which.

## 3. GLSL Studies: 454 shaders to read
https://github.com/gokayfem/glsl-studies (MIT, about 1.2k stars)
- **What:** 454 procedural graphics studies in GLSL ES 3.00 for WebGL2, in about 30 collections (cloth, fur, terrain, volumes, atmospheric optics). Each has shader source and a rendered preview.
- **Try in 10 min:** browse the preview gallery in the README, pick one, and read the fragment shader. To run it, draw a full-screen triangle in WebGL2 and set `uResolution` to the canvas size.

## 4. Ohmwork: circuits you can poke
https://ohmwork.linjiejim.com (code: https://github.com/linjiejim/ohmwork, MIT, about 1.3k stars)
- **What:** an interactive electronics course: 57 lessons in 13 chapters, from basic components to analog, digital, MCUs, RF and PCB design, ending with Arduino Uno, Raspberry Pi Pico and ESP32-DevKitC board teardowns. Draggable experiments, 3D views and 12 calculators.
- **Heads-up:** the lessons are in Chinese (the repo has an English README). No sign-up; works on phones.
- **Run locally:** `npm install` then `npm run dev`.

## 5. Ternary Bonsai 2.5 27B: a coding model in 5.9 GB
https://prismml.com/news/bonsai-2-5-27b
- **What:** PrismML's ternary-weight model based on Qwen3.8 27B, tuned for agentic coding and tool use. Released 24 Nov 2026 under **Apache 2.0**, with a **5.9 GB** footprint.
- **Claimed:** 75.6 on SWE-bench Verified (PrismML's own numbers).
- **Run it:** llama.cpp on NVIDIA/Intel GPUs (GGUF) or MLX on Apple devices. Weights: https://huggingface.co/collections/prism-ml/bonsai-25-27b

## Bonus read
"AI made self-hosting fun again" (26 Nov 2026, 1,166 points on HN): keep your server config in Git, let Renovate open update PRs, and deploy on push. https://janlukas.blog/posts/ai-self-hosting

## Sources (checked 4 Dec 2026)
- https://adventofcode.com/2026/about
- https://github.com/alesha-pro/llm.asm
- https://github.com/gokayfem/glsl-studies
- https://github.com/linjiejim/ohmwork
- https://prismml.com/news/bonsai-2-5-27b
- https://huggingface.co/collections/prism-ml/bonsai-25-27b
- https://janlukas.blog/posts/ai-self-hosting

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
