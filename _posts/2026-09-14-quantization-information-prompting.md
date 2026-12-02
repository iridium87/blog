---
layout: post
title: "Quantization – Information – Prompting"
date: 2026-09-14 10:00:00 +0100
categories: [AI, LLM, notes]
---

A few observations from the local-LLM side.

**On quantization**

Quantization seems to affect MoE models much more than dense ones. A dense model holds up pretty well at Q4, while a MoE model can make significant errors at that level — though it recovers noticeably by Q6.

**On information**

The real value in AI isn't the software itself, but the knowledge of how to interrogate it.

**On prompting**

As models advance and new behaviour gets baked directly into their weights, I've come to realise that heavy system prompts can actually degrade model capability — though not universally. Not all models are equal, and it depends on the use case. It seems as though tools such as harnesses will simply get baked into the models; they'll eventually "learn" the tools themselves.

---

<p style="text-align:center">∎</p>
