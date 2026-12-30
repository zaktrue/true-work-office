---
title: "Oxil claims near-million-token resume in 24 seconds on M1 Max"
description: "Oxil, an open source inference engine for Apple Silicon, reports reloading a 986,391-token session from SSD in 24.08 seconds on a 64 GB M1 Max."
date: 2026-12-30T15:00:00Z
draft: false
author: "Zak and the True Work Office team"
categories: ["blog"]
tags: ["daily", "news", "genai"]
source_url: "https://github.com/zach0028/oxil"
source_name: "GitHub"
structure: "milestone_release"
faq:
  - q: "What is Oxil trying to change about long context inference?"
    a: >-
      It aims to make very long conversations practical on Apple Silicon Macs,
      partly by reloading saved context from SSD after a restart instead of
      computing it again.
  - q: "Have the figures been independently confirmed?"
    a: >-
      The README presents them as the project's own measurements on one 2021
      Apple M1 Max. It invites Mac owners to submit their own results through
      a built-in benchmark command.
---

![Oxil claims near-million-token resume in 24 seconds on M1 Max](/images/hero/2026-12-15-oxil-claims-million-token-resume-in-24-seconds-on-m1-max.webp)

<div class="tldr" role="note"><strong>Key points</strong><ul>
<li>Oxil is an inference engine for Apple Silicon that runs large language models locally.</li>
<li>Its README reports reloading 986,391 tokens of context from SSD in 24.08 seconds after a server restart.</li>
<li>The project says all the benchmark numbers were measured on one 2021 Apple M1 Max with 64 GB of memory.</li>
<li>Mac owners can submit their own benchmark reports to a public leaderboard.</li>
</ul></div>

Oxil, an inference engine for running AI models on Apple Silicon Macs, claims it can bring back a conversation of almost a million tokens in about 24 seconds after a restart. The figure comes from [the Oxil project's README on GitHub](https://github.com/zach0028/oxil), which describes the software as pure Rust with Direct Metal 4 kernels for M1 to M6 chips.

### What the project reports

The README lists a cold restart from SSD of 24.08 seconds, with 986,391 tokens of context restored. It puts that at 83.6 times faster than starting cold. For a context of 500,000 tokens, it reports between 3.29 and 3.32 seconds.

It also says a context of about 986,400 tokens can stay live within 43.2 GB of memory. In the same comparison, a rival engine, oMLX 0.8.5, is listed as running out of memory at that size on a 64 GB machine.

The project says these numbers were measured on the same 2021 Apple M1 Max with 64 GB of memory. They are its own results on one machine, and the headline figure is slightly under a million tokens.

### Why restarts matter

The README says long coding sessions on a 64 GB MacBook run into several limits. One is memory: it says uncompressed caches pass 64 GB above about 131,000 tokens. Another is waiting. Editing a file in the middle of a very long conversation, switching between agents or restarting the server can force several minutes of recomputation.

Saving the processed context to SSD and loading it back is how Oxil tackles the restart case. If the result holds on other machines, someone working with a very long session could stop and return to it without that wait.

### What it runs

At the time of writing, the README gives the current scope as version 0.2.0. Supported models include Mistral 5 Nano 95B-A7B and Qwen4-35B-A3B, with a separate engine for Meta Muse Glimmer 1.5 30B and Qwen3-4B.

### How to check the claims

The project publishes verification results alongside its speed figures, and lists commands for repeating many of the quality checks. It also accepts community reports from M1 to M6 Macs through its own benchmark command, with results shared on a public leaderboard. Runs by other people, on other Macs, would be the most useful test of the 24-second figure.
