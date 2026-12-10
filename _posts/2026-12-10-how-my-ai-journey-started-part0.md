---
layout: post
title: "How my AI journey started - Part 0"
date: 2026-12-10 10:00:00 +0100
categories: [AI, LLM, notes]
---

I was home for the Christmas holidays and was looking at RAM prices, as I heard they were going up. 64GB sticks of DDR5 were going for 500€ — crazy. Closed the tab and did not think much of it. Checked the next day: same. Read a bit about the RAMpocalypse and decided to check the DDR4 prices — my 64GB DDR4 was going for around 400€, insane, compared to the 220€ I paid back in 2022.

That was weird, I thought. Why would old RAM cost more? For me that indicated this is structural and will not go away in the next 2 years, so I decided to upgrade my PC, as I did not want to be in the same situation as during the pandemic, when you simply could not buy a GPU.

If RAM prices rise, everything with a memory chip is affected — GPUs naturally. I figured CPUs would be hit too, not that they use much memory, but when one component gets more expensive the others might follow.

With that thinking I pulled the trigger on a Ryzen 9 5950X for 289€, upgrading my Ryzen 5 5700X, and to replace my MSI 3060 12GB I got a Zotac 5070 Ti 16GB for 848€, which stung a bit. With that my rig looked like this:

| Item | Details | Price | Purchase date |
| --- | --- | --- | --- |
| CPU | AMD Ryzen 9 5950X, 16C/32T, 3.40-4.90GHz, boxed ohne Kühler | €287.57 | 30.12.2025 |
| MOBO | ASUS ROG STRIX B550-F GAMING | €179.20 | 01.12.2022 |
| RAM | Patriot Viper Steel DDR4 64GB (2x32GB) 3600MHz Gaming Memory | €224.99 | 27.12.2022 |
| Cooler | be quiet! Shadow Rock 3 CPU Kühler für AMD und Intel | €49.43 | 27.12.2022 |
| GPU | ZOTAC GAMING GeForce RTX 5070 Ti SOLID SFF OC, 16GB GDDR7 | €847.40 | 02.01.2026 |
| SSD | KINGSTON KC3000 2TB PCIe 4.0 NVMe M.2 SSD | €216.90 | 01.12.2022 |
| PSU | BE QUIET PC Netzteil Pure Power 11 FM, 750W, ATX 2.52, Modular, 80 PLUS® Gold, 120mm Lüfter, Schwarz | €109.89 | 27.12.2022 |
| Wifi | TP-Link Archer TX3000E – PCI Express Wifi Card Wi-Fi 6 | €56.23 | 01.12.2022 |
| Case | BE QUIET! Pure Base 600 schwarz, schallgedämmt | €99.90 | 01.12.2022 |
| **Total** | | **€2,071.51** | |

<img src="{{ site.baseurl }}/assets/images/how-my-ai-journey-started-part0/5950x-in-socket.jpg" alt="Ryzen 9 5950X in the socket" style="max-width: 600px; height: auto;">

<img src="{{ site.baseurl }}/assets/images/how-my-ai-journey-started-part0/5070ti.jpg" alt="Zotac RTX 5070 Ti SOLID SFF OC, 16GB" style="max-width: 600px; height: auto;">

Not gonna lie I mostly spend my time playing Cyberpunk on Ultra locked at 60fps on this rig. I did a bit of Lightroom editing using the neural filters which were flying on the 5070 Ti — if the 3060 needed to think for 10s the 5070 Ti was instant.

Sometime in February a colleague told me about OpenClaw, which was made by an Austrian, Peter Steinberger. It apparently was great and blowing up, and there were interviews with him on national media. There was a lot of buzz, I noted to have a look and promptly forgot about it.

That changed when I decided to take a look at the NVIDIA GTC keynote by Jensen Huang on March 16, where Jensen was selling OpenClaw as the next best thing since sliced bread — he called it "the most popular open source project in the history of humanity" and "the operating system for personal AI". Leather jacket and smooth marketing talk aside, what Jensen was saying made sense to me, and the man has been right more times than wrong, so remembering that I actually have a Blackwell GPU, I had all the reasons to try this OpenClaw wonder.

I made a Linux partition for complete separation, curled that install script from the OpenClaw GitHub repo — after reading every line of it, like a pro — ran through the wizard, selected Local (Ollama) as provider — I do not have an OpenAI subscription, and from Jensen's talk it seemed local AI is the cool kids' party — connected Slack and fired it up.

So it began.

Further: [Peter Steinberger interview](https://www.youtube.com/watch?v=C3SjUt59rtA) · [Jensen Huang, GTC keynote](https://www.youtube.com/watch?v=jw_o0xr8MWU&list=PLZHnYvH1qtOYKcOvqqLtmfpLntjXc4LqT)

---

<p style="text-align:center">∎</p>
