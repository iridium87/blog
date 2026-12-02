---
layout: post
title: "You can't verify an LLM with another LLM"
date: 2026-10-05 10:00:00 +0100
categories: [AI, LLM, notes]
---

It's tempting to run a second model to check the first — ask B to verify A. But the models are trained on overlapping data, so they'll statistically give similar answers: same blind spots, same failures. Asking one to review the other is closer to a mirror confirming what you already saw than to an independent second opinion. And on a genuinely novel case — something outside the training data — you don't even get that weak agreement. Just two confident guesses.

So checking an LLM with an LLM doesn't really verify anything. Control of the output has to come from somewhere independent of the models: tests, a compiler, sanitizers, your own reasoning.

---

<p style="text-align:center">∎</p>
