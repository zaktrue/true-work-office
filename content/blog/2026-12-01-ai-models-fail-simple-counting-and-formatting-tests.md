---
title: "Top AI Models Still Slip on Simple Counting and Formatting When Asked Repeatedly"
description: "Top AI models get simple text and image tasks right 95 to 98 percent of the time on one try, but score no more than 90.7 percent on a measure where every repeat and variant must succeed."
date: 2026-12-08T15:00:00Z
draft: false
author: "Zak and the True Work Office team"
categories: ["blog"]
tags: ["daily", "news", "ai-industry"]
source_url: "https://www.kaggle.com/benchmarks/deepmind/hfe"
source_name: "Google DeepMind on Kaggle"
structure: "practice_shift"
faq:
  - q: "Why does an easy test matter for everyday study?"
    a: >-
      A model may answer confidently while miscounting or ignoring a format
      instruction when layout changes, so checking process matters as well as
      outcome.
  - q: "How is the test scored?"
    a: >-
      Each prompt is tested six times and marked on the final answer alone, with
      a family pass metric demanding consistent success across variants.
---

![Top AI Models Still Slip on Simple Counting and Formatting When Asked Repeatedly](/images/hero/2026-12-01-ai-models-fail-simple-counting-and-formatting-tests.webp)

<div class="tldr" role="note"><strong>Key points</strong><ul>
<li>Humanity's First Exam uses 544 prompts in 136 families to test basic text and image skills.</li>
<li>Prompt families were kept only when at least three of four human testers solved the seed without tools.</li>
<li>GPT-6.2 Astra (Xhigh) led the 24 November 2026 leaderboard with a 90.7 percent score on the strict family pass measure.</li>
<li>Only 112 prompts are public under CC-BY-4.0, with the rest held for private offline evaluation.</li>
</ul></div>

Imagine a student pasting a diagram exercise into a chatbot: count the shapes, note the colours, return the answer in a set layout. The response arrives quickly and reads confidently, yet the count is off by one.

Errors of that kind are easy to miss because the work seems too basic to verify, which means a missed symbol or a broken format rule can travel straight into submitted work. The issue sits at the centre of the [Google DeepMind benchmark page on Kaggle](https://www.kaggle.com/benchmarks/deepmind/hfe) for Humanity's First Exam, a test of whether frontier models complete elementary text and image tasks with consistency.

Instead of following the usual path of harder examination questions, the test concentrates on routine capacities such as object counting, colour and symbol recognition, spatial tracking, basic arithmetic, strict formatting and false premise checks. According to the page, updated in late November 2026, the 544 prompts were newly written and organised into 136 families, each with a seed prompt plus three variants that keep the logic while altering wording or visual layout. A family was kept only when at least three of four human testers solved its seed without tools, which keeps the set to tasks most people can do unaided. The seeds were also calibrated to trip up at least one frontier model when they were written, so the set is chosen to expose machine errors rather than to sample everyday tasks at random.

To reduce contamination, only a stratified public subset of 112 prompts is released openly under CC-BY-4.0, while the rest is reserved for private evaluation without internet access. Each prompt is tested six times and marked by an automated judge on the final answer alone, with a family pass metric that demands consistent success across variants.

The leaderboard dated 24 November 2026 puts OpenAI models ahead on that strict measure, called Family pass^4, which estimates from six draws per prompt the chance that all 16 sampled draws across a four-prompt family (four per prompt) succeed. GPT-6.2 Astra (Xhigh) scores 90.7 percent and GPT-6.2 Sol (Xhigh) 87.5 percent, followed by Google Gemini 4 Neon (High) at 85.6 percent. Anthropic's models score lower, with Claude Opus 5.5 (Max) at 70.0 percent, Claude Sonnet 5.5 (Max) at 65.6 percent and Claude Haiku 5.5 (Max) at 42.5 percent; the page notes that safety refusals score zero and that hedging without committing to an answer was more common in failed Anthropic answers than in those from Google or OpenAI. On a single try the top models reach 94.9 to 97.7 percent, and the models on the leaderboard solve 98.9 to 100 percent of families at least once, so the weakness lies in reliability under repetition and slight variation rather than in raw problem solving ability. The page also invites community task contributions, offering 50,000 dollars in swag for authors of winning submissions, who will be cited by name in an upcoming Google blog post; winning submissions may also be included in a future version of the dataset. [Google's announcement](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/) says the contribution competition runs until 15 December 2026.

## Why routine errors matter

For study, the lesson concerns evidence rather than permission. A tool that handles difficult questions may still miscount, misread a symbol or ignore a format instruction when the layout changes, so checking needs to focus on process as well as outcome. Keeping the original prompt, repeating with a slight rephrase, insisting on shown working and testing false premises turns the benchmark insight into ordinary academic hygiene.

If the strongest models lose accuracy when wording or layout shifts slightly, what should count as sufficient verification before machine-assisted work is treated as finished?
