---
title: "Knuth's bug-report moratorium, and how to report bugs that get read"
---

# Knuth's bug-report moratorium, and how to report bugs that get read

## What happened
Donald Knuth's official page (https://www-cs-faculty.stanford.edu/~knuth/moratorium.html) announces a temporary moratorium: LLMs have made readers so productive that error reports arrive faster than he can check them, and most of the recent reports he sampled repeated errors already submitted. He will not look at reports submitted after **25 November 2026** until he posts an updated list of known errors for the book in question.

## The reward
- His books page (https://www-cs-faculty.stanford.edu/~knuth/books.html): the first person to report a bona fide error not already on the errata lists is entitled to at least **0x$1.00 ($2.56)**.
- His 2008 news page (https://www-cs-faculty.stanford.edu/~knuth/news08.html) explains why personal checks stopped: it was no longer safe to write them, so he now issues "personal certificates of deposit" at the Bank of San Serriffe, in hexadecimal dollars (0x$).
- The bank's page (https://www-cs-faculty.stanford.edu/~knuth/boss.html) lists account balances; par value 0x$1 = USD 2.56.

## How to report a bug to any project
1. **Search first.** Errata lists, open AND closed issues, the changelog. If it's known, add new detail to the existing issue.
2. **Reproduce it yourself** on the latest version. If you can't, don't send it.
3. **Minimal example.** The smallest input or code that still breaks.
4. **Expected vs actual**, plus version, OS and exact steps.
5. **One bug per report**, using the project's issue template and CONTRIBUTING.md.
6. **Your own words.** curl's vulnerability page asks reporters not to paste massive AI-generated explanations (https://curl.se/dev/vuln-disclosure.html).
7. **Disclose AI.** curl's contribute page: "If you asked an AI tool to find problems in curl, you must make sure to reveal this fact in your report." It also says they ban users immediately who submit made-up fake reports (https://curl.se/dev/contribute.html).

## Copy-paste template
```
Title: <component>: <what breaks> when <condition>
Version / OS:
Steps to reproduce (minimal):
Expected:
Actual:
Already checked: <issues / errata searched>
AI use: <none / how you used it>
```

## Sources (checked 3 Dec 2026)
- https://www-cs-faculty.stanford.edu/~knuth/moratorium.html
- https://www-cs-faculty.stanford.edu/~knuth/books.html
- https://www-cs-faculty.stanford.edu/~knuth/news08.html
- https://www-cs-faculty.stanford.edu/~knuth/boss.html
- https://curl.se/dev/contribute.html
- https://curl.se/dev/vuln-disclosure.html

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
