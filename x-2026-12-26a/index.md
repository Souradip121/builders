---
title: "7 AI concepts, the interview question and the follow-ups"
---

# 7 AI concepts, the interview question and the follow-ups

Say each one in your own words. If you built something with it, use that as your example.

## 1. Tokens
Small chunks of text a model reads and writes.
- **They ask:** Why did your API bill double?
- **They ask next:** How would you cut it? *Send less text, ask for shorter answers, reuse repeated prompts with caching, use a smaller model for easy work.*

## 2. Context window
The most text a model can look at once: prompt, files and its own reply.
- **They ask:** The PDF is too long. Now what?
- **They ask next:** If it fits, should you send all of it? *Not always. It costs more, it's slower, and details in the middle can get missed.*

## 3. Embeddings
Text turned into a list of numbers, so similar meanings sit close together.
- **They ask:** Why not keyword search?
- **They ask next:** When is keyword search better? *Exact things: error codes, names, order numbers. Many systems use both.*

## 4. RAG
Find the right pages first, then answer from them.
- **They ask:** How would you build a bot for our docs?
- **They ask next:** It gives a wrong answer. Where do you look first? *At what it fetched. If the right page wasn't there, the search is the problem, not the model.*

## 5. Fine-tuning
Extra training on your own examples.
- **They ask:** Would you fine-tune it on our FAQ?
- **They ask next:** When would you? *When a good prompt with examples still can't hold the format or style, and you have clean examples.*

## 6. Tool calling
The model asks for a function. Your code runs it and sends the result back.
- **They ask:** Does the model run the code itself?
- **They ask next:** What can go wrong? *Wrong inputs, or text on a web page telling the model what to do. So check inputs, limit what each tool can do and ask before anything risky.*

## 7. Evals
A fixed set of questions with known good answers, run after every change.
- **They ask:** How do you know it got better?
- **They ask next:** Where do the questions come from? *Real failures. Every bug you fix becomes one more test.*

## Practise like this
Pick one concept a day. Explain it in 30 seconds without the word itself. Then answer the follow-up.

## Read more (official docs)
- Tokens, context and tool use: <https://platform.claude.com/docs/en/home>
- Embeddings: <https://ai.google.dev/gemini-api/docs/embeddings>
- Prompting and evals: <https://developers.openai.com/api/docs>

Links checked 24 Dec 2026. The questions are my own list of common ones, not from any one company.

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
