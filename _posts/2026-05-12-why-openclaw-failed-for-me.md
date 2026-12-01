---
layout: post
title: "Why OpenClaw failed for me: a post-mortem"
date: 2026-05-12 10:00:00 +0100
categories: [AI, LLM, technical]
---

OpenClaw has a really smart system for saving chat state and general memory and reinjecting it back into the LLM. It's great — and, at scale, wasteful. If you consider how much memory will need to be reinjected after a year of chats, a large LLM like ChatGPT has the context for it, but you pay for it, literally.

What went bad on my end were opaque Ollama defaults, which quietly capped OpenClaw's context and killed its capabilities. I could run a smart model with a 4k context that could barely fit OpenClaw's warmup prompts, or run Nemotron 4B, which had the context but not the thinking to process the requests.

<!-- Optional: drop in one rough number here for concreteness, e.g. "My warmup prompt alone was ~4k tokens — a third of my window before a real task even started." Delete this line if you don't use it. -->

That's not an OpenClaw issue — it's a configuration problem. But the underlying problem is the real one: how do we inject just the context a topic needs, without blowing the token limit?

How did I solve it? Simple: just insert what you need at the system prompt or the start of the chat. Transparent, clean, full control, deterministic, efficient. It's also tedious and open to human error. Until there's a better way to do memory injection — or until we get more used to LLMs — I think this is the way to go.

<!-- Optional: add a short before/after here — the bloated reinjected context vs. your tight, curated prompt. Delete this line if you don't use it. -->

---

<p style="text-align:center">∎</p>
