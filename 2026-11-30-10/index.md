---
title: "GitHub repos to nerd out on this week (part 1)"
---

# GitHub repos to nerd out on this week (part 1)

Five open-source repos that were trending on GitHub and Hacker News this week. Each one is described only from its own README (checked 29 Nov 2026), with its licence and what you'll learn by reading the code. Read before you run anything.

## 1. fast-anything: rewrite only the slow 5%
https://github.com/EL4CTEO/fast-anything (MIT)
- **What:** "Don't rewrite it in Rust. Rewrite the 5% that's slow." It profiles an app, ranks functions by time, records real calls, generates a one-function Rust crate for your coding agent, then replays the recorded calls to check the port behaves the same.
- **Languages:** Python, JS/TS, Ruby, Java, Kotlin, Go, PHP, C/C++, C#, R.
- **Safety net:** up to 500 recorded calls plus edge cases (NaN, -0.0, empty and non-ASCII input); every 5th call is held back from the agent; nothing is switched on until all cases match; `FAST_ANYTHING_DISABLE=1` runs the original.
- **You learn:** profiling, FFI and how to test that two implementations agree.

## 2. riemann-hypothesis: a proof a computer checks
https://github.com/leanprover-community/riemann-hypothesis (Apache-2.0)
- **What:** a community-maintained Lean formalisation of the 2026 proofs of the Riemann Hypothesis and of GRH for Dirichlet L-functions. `src/Main.lean` proves five theorems; `Challenge.lean` states the same five with `sorry`. A tool called Comparator checks that Main proves exactly those statements using only the standard axioms, and Lean's kernel and the nanoda checker must both accept it. About 300,000 lines.
- **Try:** `lake exe cache get`, then `lake build` (needs Python 3.11+ and curl 7.71+).
- **You learn:** what "formally verified" means, and how Lean and Mathlib are organised. Start with `GUIDE.md`.

## 3. minecraft-server-on-orange-cloud: a server that sleeps
https://github.com/sshkeda/minecraft-server-on-orange-cloud (MIT)
- **What:** a Paper Minecraft Java server running entirely on Cloudflare. Spectrum takes the TCP connection on port 25565, a Worker and a Durable Object start the container and relay traffic. After 10 minutes with nobody online it saves and shuts down; the next connection wakes it in about 30 seconds. The world is backed up to R2.
- **Cost (per README):** fixed $25–30 a month (Workers Paid $5 + a Pro zone, since Spectrum isn't on Free zones) plus container usage. So: read it, don't deploy it on a whim.
- **You learn:** scale-to-zero design, Durable Objects and TCP proxying.

## 4. neonclipping: a local 9:16 clipper
https://github.com/iamajmeena/neonclipping (AGPL-3.0 since 24 Nov 2026; earlier versions MIT)
- **What:** paste a YouTube, Twitch or Kick link (or an MP4) and get captioned 1080x1920 clips. It scans audio for loud moments first, uses YouTube captions or local faster-whisper, lets a local Ollama model pick moments and write titles, then renders with FFmpeg.
- **Needs:** Python 3.10–3.13 (3.11+ recommended), FFmpeg; Ollama and an NVIDIA GPU optional. The Mac installer is marked untested.
- **You learn:** a real media pipeline: yt-dlp, Whisper, OpenCV, FFmpeg, FastAPI.

## 5. Brazil's tax calculator, open-sourced by the government
https://github.com/ReceitaFederal/calculadora-rtc-regime-regular (MIT)
- **What:** Brazil's federal revenue service (Receita Federal) published its tax calculator on GitHub under MIT, announced 16 Nov 2026. It's a REST API that calculates the new CBS, IBS and Selective Tax and validates tax groups for electronic invoices.
- **Stack:** Java 25, Spring Boot 4.1.2, SQLite, Flyway, OpenAPI. Run `./mvnw flyway:migrate` (with its config) first, then `./mvnw spring-boot:run -Dspring-boot.run.profiles=offline`.
- **You learn:** how a government encodes law as code, and how a production Spring Boot API is laid out.

## Sources (checked 29 Nov 2026)
- https://github.com/EL4CTEO/fast-anything
- https://github.com/leanprover-community/riemann-hypothesis
- https://github.com/sshkeda/minecraft-server-on-orange-cloud
- https://github.com/iamajmeena/neonclipping
- https://github.com/ReceitaFederal/calculadora-rtc-regime-regular
- https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/novembro/receita-federal-publica-primeiro-codigo-fonte-aberto-no-github-e-amplia-transparencia-da-reforma-tributaria

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
