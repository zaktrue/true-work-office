---
title: "Anthropic's SDLC guidance ties lighter review to risk levels"
description: "Anthropic advises software teams to fix the stage where work waits longest, and to lighten review only on lower-risk changes as their data supports it."
date: 2026-12-24T15:00:00Z
draft: false
author: "Zak and the True Work Office team"
categories: ["blog"]
tags: ["daily", "news", "ai-industry"]
source_url: "https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start"
source_name: "Claude"
structure: "policy_breakdown"
faq:
  - q: "What should be in place before a team starts?"
    a: >-
      Anthropic says at least one team should already use Claude Code on real
      work every week. Agents should be able to read the codebase and ticket
      systems, usage data should be exported, limits should be set on what
      agents can reach, tests and the build should run with one command, and a
      named person or team should own the rollout.
  - q: "What risk levels does the guidance suggest?"
    a: >-
      It suggests that a senior engineer and the control owner sort recent
      changes into three lists: exploration, routine and critical.
---

![Anthropic's SDLC guidance ties lighter review to risk levels](/images/hero/2026-12-18-anthropic-s-sdlc-guidance-makes-risk-categories-the-approval.webp)

<div class="tldr" role="note"><strong>Key points</strong><ul>
<li>Anthropic advises teams to find the stage where work waits longest, fix it with one team, then move to the next.</li>
<li>Recent changes are sorted into exploration, routine and critical lists, which tell a reviewer how closely to look.</li>
<li>A person can still approve every change. Teams can later test whether low-risk changes can safely use fewer approvals.</li>
<li>Anthropic says merged pull requests to the Claude Code codebase more than doubled from June to September, while the share it had to revert fell by more than 40 per cent.</li>
</ul></div>

Anthropic has published [guidance on where to start with an AI-native software development lifecycle](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start), or SDLC. Its main advice is not to change everything at once. Teams should find the stage where work waits the longest, fix it with one team, then move to the next one.

The article expands on an earlier Anthropic playbook. It says AI-assisted coding gets more work moving, but that work then backs up at code review and release evidence.

### Before a team starts

The guidance says a team is ready for the first step when several statements are true for at least one team. The team already uses Claude Code on real work every week. Agents can read and check the codebase and ticket systems. Usage, cost and tool failures are visible in a system the organisation already monitors. There are limits on what agents can reach, and tests and the build run with one command. A named person or team owns the rollout, with a senior leader as champion.

Anthropic says its own sandbox, which limits where commands can write and which sites they can reach, cut permission prompts by 84 per cent in internal use.

### Three steps

The first step is to agree overall targets across engineering, security, product and release, with one number for speed and one for quality. The second is to find the bottleneck by measuring how long work waits at each stage. The third is to fix that bottleneck on one real change and compare the result with the starting point.

### How risk levels affect review

Setting risk levels is part of the first step. A senior engineer and the control owner sort recent changes into three lists: exploration, routine and critical. The guidance says a person can still approve every change, and that the lists tell that person how closely to look.

Fewer approvals come later. In the third step, a team can test whether low-risk changes can safely use fewer of them. Anthropic says stronger safeguards should come first, and that review should be lightened on lower-risk changes only "as your data supports it".

### Anthropic's own results

For its Claude Code team, Anthropic says the target was for most pull requests to merge with at most one person involved, including the author, without an increase in reverts or incidents. From June to September, it says, merged pull requests to the Claude Code codebase more than doubled, while the share that had to be reverted fell by more than 40 per cent.

These are Anthropic's figures about its own team and its own product. The article itself notes that pull requests are an imperfect measure of productivity. Teams that follow the advice would need their own baseline to know whether it works for them.
