---
layout: post
title: "On spec decoding"
date: 2026-10-20 10:00:00 +0100
categories: [AI, LLM, notes]
---

Speculative decoding doesn't do less work — it does more. It burns extra FLOPs; the whole point is that it trades a memory-bound operation for a compute-bound one. LLM inference is usually bottlenecked by reading the weights from memory, not by the math, so spec decoding spends the spare FLOPs to get more tokens out per step.

The catch is that you have to balance compute and memory carefully — get it wrong, and the extra FLOPs eat the speedup.

---

<p style="text-align:center">∎</p>
