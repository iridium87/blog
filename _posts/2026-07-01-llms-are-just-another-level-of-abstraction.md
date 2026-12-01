---
layout: post
title: "LLMs are just another level of abstraction"
date: 2026-07-01 10:00:00 +0100
categories: [AI, LLM, notes]
---

People used assembly to write CPU instructions instead of punch cards. Then came the compiler and C, which introduced a human-understandable language. Then C with classes — *aka C++* — building up the abstraction layers. Then garbage collectors, and Python. Now we have LLMs abstracting the act of writing code itself. So is an LLM just another level of abstraction?

> C > C++ > Python > LLM

I think so. Using an LLM lets you focus on the highest level of abstraction — how to design your software, what connects to what, and how. But here's the kicker: **a higher level of abstraction doesn't remove complexity — it moves it.** Just as using a garbage collector doesn't mean there are no pointers and your memory usage is lean and efficient, using an LLM does NOT mean your code is clean, lean, and performant. You're just outsourcing. And that's before even getting into the fact that LLMs are probabilistic by nature and can confidently give wrong results.

So, as with most things in life, it comes down to what you want to do. Making a CRUD app to spin on localhost…? Use an LLM. Making MISRA-compliant software? I hope you wrote that.

---

<p style="text-align:center">∎</p>
