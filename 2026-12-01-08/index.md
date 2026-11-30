---
title: "5 habits that keep you hireable when AI writes the code"
---

# 5 habits that keep you hireable when AI writes the code

AI tools can write most of a student project now. Interviews still ask *you* to explain it, debug it and defend it. These 5 habits use only free tools.

## Why this week
A blog post titled "Does Task Framing Change How Claude Code Works? A Preliminary Study" reached 990+ points on Hacker News this week. It kept one model and two tasks fixed and changed only what the prompt said about how the code would be used. On GPU-kernel tasks, a first run of 8 tasks showed a 25% lower speed-up score with the added framing; a larger rerun on 36 tasks showed 7%, which the author calls statistically inconclusive. The author also says the results do not show deliberate underperformance. Whatever you think of the debate, the takeaway for students is simple: verify the code, don't trust it.

## 1. Read every diff
- `git diff` shows unstaged changes; `git diff --staged` (same as `--cached`) shows what you're about to commit. Docs: https://git-scm.com/docs/git-diff
- Rule: if you can't explain a line, you don't commit it.

## 2. Run it before you trust it
- VS Code debugger (free): F9 sets a breakpoint, F5 starts or continues, F10 steps over, F11 steps into, Shift+F11 steps out. Docs: https://code.visualstudio.com/docs/debugtest/debugging
- Bug appeared somewhere in the last 30 commits? `git bisect start`, mark `good`/`bad`, and Git binary-searches to the first bad commit. `git bisect reset` when done. Docs: https://git-scm.com/docs/git-bisect

## 3. Write the test first
- **pytest** (Python 3.10+ or PyPy 3, free and open source): https://docs.pytest.org/
  ```python
  def inc(x):
      return x + 1

  def test_answer():
      assert inc(3) == 4
  ```
- **Vitest** (JS/TS, needs Vite 6.4+ and Node 22.12+): `npm install -D vitest`, files named `*.test.js`. https://vitest.dev/guide/
- Write the failing test yourself. Then let the AI make it pass. You own the spec.

## 4. Explain your code out loud
- A 2-minute walkthrough of your project: the problem, the design, one trade-off.
- For every function you show: time and space complexity, and what breaks at 10x the input.
- Practise with a friend; they interrupt with "why?" every 30 seconds.

## 5. Keep a WHY log
- A `WHY.md` in every repo. One line per decision: date, decision, reason, and what the AI suggested that you rejected.
- After 10 entries you have your interview answers written down.

## Further reading
- "Everyone Can Code Now: 8 Tips for Becoming a Senior Developer in the AI Era" on dev.to (fundamentals, ask "why?", ownership): https://dev.to/sylwia-lask/everyone-can-code-now-8-tips-for-becoming-a-senior-developer-in-the-ai-era-3ig8

## Sources (checked 30 Nov 2026)
- https://xinyadu.github.io/blog/claude-code-sabotage.html
- https://news.ycombinator.com/item?id=50676390
- https://git-scm.com/docs/git-diff
- https://git-scm.com/docs/git-bisect
- https://code.visualstudio.com/docs/debugtest/debugging
- https://docs.pytest.org/
- https://vitest.dev/guide/
- https://dev.to/sylwia-lask/everyone-can-code-now-8-tips-for-becoming-a-senior-developer-in-the-ai-era-3ig8

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
