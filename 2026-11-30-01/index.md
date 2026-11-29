---
title: "Never tested? The free test kit for student projects"
---

# Never tested? The free test kit for student projects

For CS students whose projects are vibe-coded or demo-only. Five tells that a project was never tested, and the free tool that fixes each. Every tool below is free to use; prices and tiers checked 29 Nov 2026.

## Tell 1: no tests folder
- **pytest** (https://docs.pytest.org/): Python's standard test runner. `pip install -U pytest` (or `uv add --dev pytest`). Files named `test_*.py` or `*_test.py`; run `pytest`.
- **Vitest** (https://vitest.dev/): test framework powered by Vite, for JS/TS. `npm install -D vitest`, add `"test": "vitest"` to package.json scripts, name files `*.test.js`, run `npm run test` (or `vitest run` once).
- Start with one test per function you'd be scared to change.

## Tell 2: nobody tested the main flow end to end
- **Playwright** (https://playwright.dev/): open source (Apache-2.0) browser testing by Microsoft. Chromium, Firefox and WebKit on Linux, macOS and Windows; TypeScript/JS, Python, .NET and Java. Setup: `npm init playwright@latest`.
- Write ONE test: sign up, log in, do the main action, check the result.

## Tell 3: tests never run automatically
- **GitHub Actions** (https://docs.github.com/actions): standard GitHub-hosted runners are free in public repositories. Private repos on GitHub Free get an included monthly amount (expressed as $12 of compute).
- Save this as `.github/workflows/test.yml`:

```yaml
name: test
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt pytest ruff
      - run: ruff check .
      - run: pytest
```

For a JS project, swap the Python steps for `actions/setup-node`, `npm ci`, `npx eslint .` and `npx vitest run`. Add the status badge to your README.

## Tell 4: users find your bugs first
- **Sentry** (https://sentry.io/pricing/): error monitoring with stack traces. Developer plan: free forever, 1 user, 5k errors.
- Python: `pip install sentry-sdk`, then `import sentry_sdk` and `sentry_sdk.init(dsn="<your DSN>")` at the top of your entry point. JS SDKs are on https://docs.sentry.io/.

## Tell 5: no linter or formatter
- **Ruff** (https://docs.astral.sh/ruff/): Python linter + formatter written in Rust; Astral says 10-100x faster than Flake8 and Black. `pip install ruff`, then `ruff check` and `ruff format`.
- **ESLint** (https://eslint.org/): `npm init @eslint/config@latest`, then `npx eslint .` (needs Node.js 20.19+, 22.13+ or 24+).
- **Prettier** (https://prettier.io/): `npm install --save-dev --save-exact prettier`, then `npx prettier . --write`.

## Sources (checked 29 Nov 2026)
- https://docs.pytest.org/en/stable/getting-started.html
- https://vitest.dev/guide/
- https://playwright.dev/
- https://github.com/microsoft/playwright
- https://docs.github.com/en/billing/concepts/product-billing/github-actions
- https://docs.github.com/en/actions/tutorials/build-and-test-code/python
- https://sentry.io/pricing/
- https://docs.sentry.io/platforms/python/
- https://docs.astral.sh/ruff/
- https://docs.astral.sh/ruff/installation/
- https://eslint.org/docs/latest/use/getting-started
- https://prettier.io/docs/install

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
