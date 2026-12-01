---
layout: post
title: "LLM tips and tricks from the trenches"
date: 2026-06-03 10:00:00 +0100
categories: [AI, LLM, technical]
---

A few things I noticed while actually running local LLMs:

- **One question, one chat.** If you want the best possible quality, it's better to use one chat for one question and discard it than to run one long chat with massive context. For example, load a 50-page document, ask the LLM to process it and ask one question, then fork the chat to ask another. Of course this is slower, but it keeps the context "clean." Another consideration is speed: the whole chat gets re-inserted and re-processed every time, which might not be desired. Long chats are fine for "rambling," but with documents they kill performance and can introduce errors — the LLM starts basing its answers on the earlier chat rather than the ground truth of the provided document. In effect, the truth gets "diluted" by your prompts and the model's answers. If you want precise answers: one question, one chat.

- **Edit, don't re-ask.** If the LLM gives you a wrong answer, it's better to edit your prompt and resend it rather than ask again — this keeps the context clean, free of mistakes.

- **Local's real superpower: limitless chats.** Context is a hard memory limit, but the number of open chats you can have is effectively limitless. You could have 50 chats, each with a 100-page document asking a single question, and you won't hit any limits — with cloud-based AI you'd hit a rate limit on the second chat. The price is latency: the document needs to be processed and tokenized 50 times, once per chat, but that can be mitigated with cached versions.

- **Prompt precision.** Prompts need to be precise — not too explanatory, but not too vague. Less is more.

- **llama.cpp: lean on the defaults.** You might consider leaving the llama server configuration at default — a lot of it is inferred from the GGUF file — and instead keep per-model configurations for fine-tuning.

---

<p style="text-align:center">∎</p>
