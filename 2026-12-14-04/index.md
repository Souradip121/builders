---
title: "If I had to become an AI engineer in 2027: the 4-week plan (all free)"
---

# If I had to become an AI engineer in 2027: the 4-week plan (all free)

This is the plan I'd follow from zero to a shipped AI app. Every resource is free on its official site (checked 13 Dec 2026). The goal isn't a pile of certificates. It's one working app on GitHub that you can demo.

## Week 1: Python
- **Kaggle Learn: Python**: https://www.kaggle.com/learn/python. About 5 hours of interactive notebooks, with a free certificate of completion.
- Want more depth? **CS50P** (Harvard, free on OpenCourseWare): https://cs50.harvard.edu/python/. 10 weeks plus a final project, so do weeks 0–4 now.
- You're done when you can write functions, loops and file I/O without searching.

## Week 2: ML basics
- **Google Machine Learning Crash Course**: https://developers.google.com/machine-learning/crash-course. 12 modules with videos, interactive visuals and Colab exercises: regression, classification, data, neural nets, embeddings, and an intro to LLMs.
- Then **fast.ai lessons 1–2**: https://course.fast.ai/ ("A free course").

## Week 3: Deep learning + LLMs
- **fast.ai Practical Deep Learning for Coders**: 9 lessons of about 90 minutes each, using PyTorch, fastai and Hugging Face.
- **Neural Networks: Zero to Hero**: https://karpathy.ai/zero-to-hero.html. About 14.5 hours of videos that build backprop and a GPT from scratch.
- **Hugging Face LLM Course**: https://huggingface.co/learn/llm-course. "Completely free and without ads." It has no certificate.

## Week 4: Build an agent and ship it
- **Hugging Face Agents Course**: https://huggingface.co/learn/agents-course. Free, and the certificate is free too (Fundamentals after Unit 1).
- **Anthropic Academy**: https://academy.claude.com. Free courses, including Tool use with the Messages API (1.5 hr) and Introduction to Model Context Protocol (1 hr). Calling the API itself is paid.
- **Gemini API free tier** (Google AI Studio): https://aistudio.google.com/docs/pricing. Flash and Flash-Lite models are listed as "Free of charge". On the free tier, your content may be used to improve Google's products.

## The week-4 project: "Study Buddy"
1. A Streamlit app where you upload PDFs and ask questions (RAG).
2. Give it 2 tools: web search and a calculator. Use the Gemini free tier as the model.
3. Deploy it free on **Streamlit Community Cloud**: https://streamlit.io/cloud
4. Push it to GitHub with a README, a screenshot and a table of 10 test questions with the app's answers.

That repo is the proof recruiters actually open.

## Notes (so you don't get surprised)
- Hugging Face Inference Providers has no monthly free credits for free users right now.
- Creating Gradio/Docker Spaces now needs HF PRO, so use Streamlit Cloud or Vercel Hobby instead.
- DeepLearning.AI short courses are free "for a limited time" during their beta. Certificates there need PRO.

## Sources (checked 13 Dec 2026)
- https://www.kaggle.com/learn/python
- https://cs50.harvard.edu/python/
- https://developers.google.com/machine-learning/crash-course
- https://course.fast.ai/
- https://karpathy.ai/zero-to-hero.html
- https://huggingface.co/learn/llm-course
- https://huggingface.co/learn/agents-course
- https://academy.claude.com
- https://aistudio.google.com/docs/pricing
- https://streamlit.io/cloud
- https://huggingface.co/docs/inference-providers/pricing
- https://huggingface.co/docs/hub/spaces-overview

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
