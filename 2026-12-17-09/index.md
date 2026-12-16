---
title: "10 Claude Skills, ranked from useful to powerful"
---

# 10 Claude Skills, ranked from useful to powerful

Checked on Anthropic's official pages and repo on 16 Dec 2026 (repo commit c82f95b, 4 Dec 2026).

## What a skill is
"Skills are folders of instructions, scripts, and resources that Claude loads dynamically." Each one has a `SKILL.md` file with a `name` and a `description`. Only those load at startup (about 100 tokens per skill); the rest loads when the skill is triggered. https://support.claude.com/en/articles/12512176-what-are-skills · https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview

## The 10 (all at https://github.com/anthropics/skills)
1. **pdf**: extract text and tables, merge, split, rotate, watermark, fill forms, OCR scanned PDFs. https://github.com/anthropics/skills/tree/main/skills/pdf
2. **docx**: create, read and edit Word documents, incl. tables of contents, page numbers, tracked changes. https://github.com/anthropics/skills/tree/main/skills/docx
3. **pptx**: create, read and edit decks (.pptx/.potx), speaker notes, templates. https://github.com/anthropics/skills/tree/main/skills/pptx
4. **xlsx**: spreadsheets (.xlsx/.csv/.tsv): formulas, formatting, charts, cleaning messy data. https://github.com/anthropics/skills/tree/main/skills/xlsx
5. **doc-coauthoring**: a step-by-step workflow for co-writing docs, proposals, technical specs and decision docs. https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring
6. **frontend-design**: guidance for distinctive UI that doesn't "read as templated defaults". https://github.com/anthropics/skills/tree/main/skills/frontend-design
7. **web-artifacts-builder**: complex, multi-part claude.ai HTML artifacts with React, Tailwind and shadcn/ui. https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder
8. **webapp-testing**: tests local web apps with Playwright, incl. screenshots and browser logs. https://github.com/anthropics/skills/tree/main/skills/webapp-testing
9. **mcp-builder**: a guide to building MCP servers in Python (FastMCP) or Node/TypeScript. https://github.com/anthropics/skills/tree/main/skills/mcp-builder
10. **skill-creator**: create and improve skills, run evals and benchmark how well a skill performs. https://github.com/anthropics/skills/tree/main/skills/skill-creator

The repo says its skills are "provided for demonstration and educational purposes"; docx, pdf, pptx and xlsx are the ones that power Claude's document features.

## How to install
- **Claude Code:** `/plugin marketplace add anthropics/skills`, then `/plugin install document-skills@anthropic-agent-skills` or `/plugin install example-skills@anthropic-agent-skills`. Your own skills go in `~/.claude/skills/` or `.claude/skills/`.
- **claude.ai:** turn on code execution (Settings > Capabilities), zip the skill folder (it must contain SKILL.md), then Plugins > Add > Upload. Custom skill uploads are listed for Pro, Max, Ultra, Team and Enterprise. https://support.claude.com/en/articles/12512180-using-skills-in-claude
- **API:** built-in skill ids `pptx`, `xlsx`, `docx`, `pdf`; custom skills upload through `/v1/skills`; needs the code execution tool.
- Custom skills don't sync between claude.ai, the API and Claude Code.
- Anthropic's advice: "Use Skills only from trusted sources."

## Sources (checked 16 Dec 2026)
https://github.com/anthropics/skills · https://support.claude.com/en/articles/12512176-what-are-skills · https://support.claude.com/en/articles/12512180-using-skills-in-claude · https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
