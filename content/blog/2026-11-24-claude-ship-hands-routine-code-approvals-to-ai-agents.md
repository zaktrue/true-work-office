---
title: "Claude Ship hands routine code approvals to AI agents"
description: "Anthropic's Claude Ship automates code review and lets AI approve routine changes under written policies."
date: 2026-12-06T15:00:00Z
draft: false
author: "Zak and the True Work Office team"
categories: ["blog"]
tags: ["daily", "news", "genai"]
source_url: "https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/"
source_name: "TechCrunch"
structure: "news_unpack"
faq:
  - q: "What safeguards were described for Claude Ship?"
    a: >-
      Anthropic suggests running the approval agent in an observe-only mode
      first. Other controls include the option to begin with a single
      repository, configurable review depth, a choice of which changes are
      escalated to a human and monthly spending limits.
---

![Claude Ship hands routine code approvals to AI agents](/images/hero/2026-11-24-claude-ship-hands-routine-code-approvals-to-ai-agents.webp)

<div class="tldr" role="note"><strong>Key points</strong><ul>
<li>Claude Ship combines generally available Code Review with beta PR Steward and Claude Approvals agents for GitHub repositories.</li>
<li>Claude Approvals applies an approval policy that the team keeps as a file inside the repository.</li>
<li>Anthropic suggests running approvals in observe-only mode first, with the option to start with a single repository and set monthly spending limits.</li>
<li>PR Steward handles failing checks, merge conflicts and review feedback, and leaves a comment on each push.</li>
</ul></div>

Anthropic is extending its coding assistant from writing software to helping teams decide whether that software is ready to release. [TechCrunch's account of the Claude Ship launch](https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/) describes a suite of agents that review pull requests, work on failing checks and, where a team's policy allows it, approve routine changes on their own.

The package, announced on 23 November 2026, centres on three parts. Code Review, which scans proposed changes, was already generally available. Two further agents, both new, are in beta. PR Steward works on failing continuous-integration checks, merge conflicts and review feedback, leaving a comment on each push. Claude Approvals goes further: it applies an approval policy that the team writes as a file stored inside the repository. That policy can draw on signals such as Code Review findings or a team's own classifiers, which Anthropic says use natural language. The suite is available to Claude Team and Enterprise customers working with GitHub repositories.

The launch responds to a bottleneck that generative coding tools helped create. AI coding tools already offered review features, but the volume of agent-generated code has slowed review and approval. Anthropic says most teams want a person to approve every change, which is easy to keep up with when people write every line, and notes that many developers now build with agents. The controls include an observe-only mode that Anthropic suggests for approvals, the option to begin with a single repository, configurable review depth, a choice of which changes are escalated to a human and monthly spending limits.

The public-interest question concerns what counts as an accountable approval. A policy file, a comment on each push and spending limits can give teams more control. They do not settle who answers for a faulty merge that passed every automated gate.

If routine approvals become another background service, alongside testing and deployment, the meaning of sign-off may quietly change from personal attestation to policy maintenance. That shift could make releases calmer and more consistent. Or it could diffuse responsibility across prompts, thresholds and defaults that few people revisit. The record of who approved what, under which rules and with what oversight, may prove more consequential than the speed of the queue. And the question of who tends that record when months pass without incident remains open.
