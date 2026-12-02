---
layout: post
title: "Mathieu Ropert: An honest take on AI coding"
date: 2026-10-22 10:00:00 +0100
categories: [AI, LLM, gamedev, notes]
---
A few passages from Mathieu Ropert's "An Honest Review of AI Programming" — one of the more grounded takes on AI coding I've read:

> The whole thing is akin to asking someone who's generally knowledgeable about a problem domain, but not the specific software or library you are using. They would reply "yeah that sounds like a thing you should be able to do" because it feels like a reasonable expectation to have and maybe is a feature in similar products. I suspect it's the same reason why when writing code an LLM would try to call a non-existing API, because based on other languages it sounds like C++ containers should have a .sort() function. Because it's the kind of thing you can do in Python and C#. That's not the case because C++ makes a strong distinction between containers, iterators and algorithms, but LLMs do not reason (despite their marketing calling it "reasoning") from first principles.

On gamedev, the over-engineering shows up in a concrete example:

> In one use case, after a long discussion, I asked it to make an optimization refactor where it would remove the Update() method of a MonoBehaviour derived object, put those objects inside a List<Foo> owned by a manager class and then run the equivalent update in the manager class as a for loop. This is a fairly common optimization in Unity games to avoid paying the cost of a (virtual) invocation of MonoBehaviour.Update() from the C++ part of the engine to the managed C# script when you have many objects of the same type.
>
> Instead of doing just that, Claude created a GameUpdateable base class with an OnUpdate() method, made Foo inherit from it, then stored the array as List<GameUpdateable> in the manager and made a loop calling GameUpdateable.OnUpdate(). While this could still be devirtualized by some C# backends, and while using a pure C# call is still a win compared to a C++ to C# call, it was still a more complex and over-engineered solution than the one I had asked. Instead of "just doing the thing", Claude had decided to apply some OOP design pattern that was uncalled for. And that wasn't a really hard thing to do, the changes were localized to maybe 2 or 3 files.

The root cause, for games:

> Research tells me this is likely due to the fact that the training data for game development (and to some extent all native programming) is poor. Languages that favour OOP dominate the training data, even after applying some filtering weights.
>
> Worse, when it comes to games, there are barely any primary sources available at all. The last AAA game to be open sourced was Doom 3, a title that released in 2004, 22 years ago. It doesn't even have multithreading. Other classics that have been released on Github over the years are usually from the 90s, complete with software rasterization or fixed pipeline OpenGL 1.2 if you're lucky.
>
> If you ask an LLM to write game code today, chances are it's been trained on hobby projects, game jams and tutorial demos, assuming it's been trained on games at all.

And his bottom line:

> Is an LLM subscription more versatile than a profiler license for the average programmer? Probably. I found it useful to speed up research in areas I wasn't familiar with. Would I use it every day if I was working on the same project all the time? Probably not. Did it radically change how I code? Not really. Is it going to replace programmers? I don't think it's there, and at this point I'm seriously doubting it ever will be.
>
> And if you find yourself using it a lot to write boilerplate code that you don't really care to review, maybe you need to invest in a better API.

I'd highly recommend his blog in general — a very good gamedev source.

Further:
- [An Honest Review of AI Programming — Mathieu Ropert](https://mropert.github.io/2026/08/04/an_honest_review_of_ai_programming/)
- [Mathieu Ropert's gamedev blog](https://mropert.github.io/tag/gamedev/)
---
<p style="text-align:center">∎</p>
