---
title: "OpenRouter's State of AI 2026: 6 numbers for students"
---

# OpenRouter's State of AI 2026: 6 numbers for students

Source: OpenRouter, "State of AI 2026" (published December 2026, data through 30 Nov 2026). https://openrouter.ai/state-of-ai/2026 · text version: https://openrouter.ai/state-of-ai-2026.md

**Read it with this caveat:** it covers OpenRouter traffic only ("OpenRouter isn't the whole market"), and the paid numbers exclude free models, bring-your-own-key traffic and internal accounts.

## The 6 numbers
1. **Scale:** 3.13 quadrillion tokens and 209 billion requests from Dec 2025 to Nov 2026. Total tokens rose 25×.
2. **Agents passed humans:** agentic API keys sent 79% of tokens in November, up from 19% in December 2025. 6 February was the first day agents used more tokens than humans. (Each key is scored by a 7-signal classifier: tool-call rate, time between requests, turns per request and more.)
3. **How agents behave (October):** 112 turns per conversation vs 6 for human keys; a tool in 80% of requests vs 1%; an average request of 86,200 tokens vs about 3,500.
4. **Open-weight models:** 73% of tokens in the week of 9 Nov (78% by 23 Nov), up from 31% in the week of 1 Dec 2025. Seven of the top ten open-weight labs are in China, with 83% of open-weight tokens over the period. Closed models still take nearly three-quarters of the money spent.
5. **Prices:** a million paid tokens cost $0.88 in the first full week of January 2026 and $0.14 by the week of 23 November (-84%).
6. **Churn:** 84% of November's tokens went to models less than 3 months old. Software implementation was the largest task (18% of classified tokens), and Claude led coding spend in 44 of 52 weeks.

## What I'd do as a student
1. **Build one small agent** with tool calling and memory, on a free model (see Gemini's free tier or OpenRouter's :free models).
2. **Keep the model swappable:** put the model name in config, not in code. The leader changes every few months.
3. **Measure it:** log every run and write 10 test cases you re-run after each change.
4. **Learn the agent basics free:** Hugging Face Agents Course (https://huggingface.co/learn/agents-course/unit0/introduction).

## Sources (checked 15 Dec 2026)
All links above.

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
