---
title: "AI Agent Toolkit, Part 1: 6 free tools to build your first agent tonight"
---

# AI Agent Toolkit, Part 1: 6 free tools to build your first agent tonight

An AI agent is a model plus tools plus a loop: it decides the next step itself, uses a tool, checks the result and keeps going until the job is done. All 6 tools below are free to start (checked 13 Dec 2026 on their official pages). They're ordered from easiest to most powerful.

## 1. n8n: drag-and-drop automations
- Repo: https://github.com/n8n-io/n8n (210k+ stars). Licence: Sustainable Use License ("fair-code", not OSI open source).
- Free: self-host the Community edition ("Without a license key, n8n runs as the free Community edition": https://docs.n8n.io/hosting/). The cloud trial needs no credit card: https://n8n.io/pricing/
- Tonight: add an AI Agent node that emails you a daily summary of an RSS feed.

## 2. Langflow: agents, visually
- Repo: https://github.com/langflow-ai/langflow (155k+ stars, MIT)
- Free: deploy it yourself or sign up for a free cloud account: https://www.langflow.org/
- Tonight: drag in an Agent component, give it a URL tool and ask it to summarise any webpage.

## 3. Ollama: free local models
- Repo: https://github.com/ollama/ollama (190k+ stars, MIT)
- Free: running models on your own hardware costs nothing ("Run models locally", "No subscription": https://ollama.com/pricing). Cloud models are billed separately.
- Tonight: run an open model such as Gemma on your laptop for a private, offline chatbot. It can also be the free "brain" for tools 4–6.

## 4. Hugging Face smolagents: agents that think in code
- Repo: https://github.com/huggingface/smolagents (30k+ stars, Apache-2.0)
- Docs: https://huggingface.co/docs/smolagents/index (works with local models via Transformers or Ollama)
- Tonight: `pip install 'smolagents[toolkit]'` and build the quickstart CodeAgent with web search.

## 5. CrewAI: a team of agents
- Repo: https://github.com/crewAIInc/crewAI (60k+ stars, MIT)
- Install: `uv tool install crewai`, then `crewai create crew <name>`. It needs Python 3.10–3.13: https://docs.crewai.com/en/installation
- Tonight: a researcher agent and a writer agent that turn any topic into a study guide.

## 6. Google Agent Development Kit (ADK)
- Site: https://adk.dev/. Repo: https://github.com/google/adk-python (22k+ stars, Apache-2.0). Available in Python, TypeScript, Go, Java and Kotlin.
- Free model: a Gemini API key from Google AI Studio. Flash models are listed "Free of charge" on the free tier: https://aistudio.google.com/docs/pricing
- Tonight:
  1. `pip install google-adk`
  2. `adk create my_agent`
  3. Put your key in `.env` as GOOGLE_API_KEY.
  4. Run `adk web --port 8000` and chat with your agent in the browser: https://adk.dev/get-started/python/

## Not on the list (and why)
- **Claude Code**: not on the Free plan (https://claude.com/pricing).
- **Gemini CLI**: its README now says "No free tier".

## Sources (checked 13 Dec 2026)
- https://github.com/n8n-io/n8n · https://docs.n8n.io/hosting/ · https://n8n.io/pricing/
- https://github.com/langflow-ai/langflow · https://www.langflow.org/
- https://github.com/ollama/ollama · https://ollama.com/pricing
- https://github.com/huggingface/smolagents · https://huggingface.co/docs/smolagents/index
- https://github.com/crewAIInc/crewAI · https://docs.crewai.com/en/installation
- https://adk.dev/ · https://github.com/google/adk-python · https://aistudio.google.com/docs/pricing

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
