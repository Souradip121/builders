---
title: "Your GitHub repo is leaking your API key: 5 free fixes"
---

# Your GitHub repo is leaking your API key: 5 free fixes

GitHub says "more than 39 million secrets were leaked across GitHub in 2024 alone" (GitHub Blog, 1 Apr 2025). A student project with an OpenAI or Gemini key in a public repo is an easy target. All five fixes below are free.

## 1. Check push protection is ON for your account
GitHub docs: push protection for users "is enabled by default" and "stops you from pushing secrets to public repositories on GitHub".
Check: profile picture → **Settings** → **Code security** → "Push protection for yourself". If the button says "Disable", it's on.
https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection

## 2. Let secret scanning watch your public repos
"Secret scanning runs automatically for free" on public repositories, across your whole Git history. Keys from partner providers, including OpenAI, Anthropic and Google, are "reported directly to the provider", which can revoke them.
https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning

## 3. Leaked one? Rotate it FIRST
Deleting the file or the commit isn't enough. GitHub: "first revoke or rotate the secret." Old commits can still be reached "in any clones or forks of your repository" and "directly via their commit hashes in cached views on GitHub". To clean history afterwards, GitHub recommends git-filter-repo (2.47 or later).
https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository

## 4. Put .env in .gitignore before the first commit
Keep keys in a `.env` file, load them as environment variables, and add `.env` to `.gitignore`. GitHub's template collection: https://github.com/github/gitignore (CC0).
- OpenAI: "Never commit your key to your repository." "Never deploy your key in client-side environments like browsers or mobile apps." https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety
- Google: "Treat your Gemini API key like a password." "Never check API keys into source control systems like Git." https://aistudio.google.com/docs/api-key

## 5. Add a pre-commit check with gitleaks
gitleaks (MIT) detects secrets in git repos and files. Add to `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.24.2
    hooks:
      - id: gitleaks
```
Then `pre-commit autoupdate` and `pre-commit install`. Note: its README says the tool is now feature-complete and gets security patches only. It still works. https://github.com/gitleaks/gitleaks

## Sources (checked 14 Dec 2026)
The GitHub docs and blog pages linked above, https://github.blog/security/application-security/next-evolution-github-advanced-security/, plus the OpenAI and Google pages.

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
