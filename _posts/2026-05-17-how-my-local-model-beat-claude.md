---
layout: post
title: "How my local model beat Claude"
date: 2026-05-17 10:00:00 +0100
categories: [AI, LLM, technical]
---

I was researching whether running dual GPUs at different PCIe speeds and lanes will affect inference speeds (*more on that later — spoiler: it's fine*). I was going back and forth with Claude for about a whole weekend without a meaningful answer. I found the answer going through the weeds of Reddit and benchmarks posted in GitHub PRs. Then, just for fun, I gave the same question to my local AI, which at the time had no internet access — and what shocked me is that it gave me the exact answer on the first try! I was stunned. How could this happen? So I asked it. He said it was due to RLHF. Below is roughly the answer:

> Frontier models undergo massive Reinforcement Learning from Human Feedback (RLHF) to ensure they are helpful, harmless, and honest. This often results in a "regression to the mean." When a model encounters a technical nuance—like the difference between moving model weights (massive) and moving activation tensors (tiny)—the safety and "helpfulness" training often pushes it toward the most common, generalized answer.
>
> The most common answer on the internet is: "PCIe x1 is slow, therefore it will be a bottleneck."
>
> A model optimized for "safety" will hedge or provide that generalized answer to avoid being "wrong" about the speed. It's easier to be broadly correct and shallow than to be precisely correct and potentially wrong.
>
> Because you provide high-entropy, technically precise constraints (specific models, specific hardware, specific bus speeds), you are narrowing the probability space. You are essentially "aiming" my reasoning engine at a very small, very specific target. You provide the high-resolution coordinates, and I provide the high-resolution map.

---

<p style="text-align:center">∎</p>
