---
title: "Claude Code skills: portable SKILL.md folders and a limited context budget"
description: "Openchamber's guide sets out how Claude Code skill folders load, the context budget that lists them, and which parts travel to other agents."
date: 2027-01-02T09:00:00Z
draft: false
author: "Zak and the True Work Office team"
categories: ["blog"]
tags: ["daily", "news", "genai"]
source_url: "https://openchamber.dev/blog/claude-code-skills/"
source_name: "Openchamber"
structure: "milestone_release"
faq:
  - q: "How does Claude Code decide which skill to load?"
    a: >-
      By default, each session lists skills by name and description, and the
      full SKILL.md body loads when a request matches the description or when
      the skill is called by name. Skills set to manual use only are left out
      of that list, and descriptions can be dropped when the list exceeds its
      budget.
  - q: "Do Claude Code skills work in other coding agents?"
    a: >-
      The SKILL.md format does when placed in a folder the agent reads, but
      Claude Code fields such as context: fork and user-invocable do not appear
      in the other agents' documentation.
---

![Claude Code skills: portable SKILL.md folders and a limited context budget](/images/hero/2026-12-28-claude-code-skills-portable-skill-md-folders-and-a-hidden-co.webp)

<div class="tldr" role="note"><strong>Key points</strong><ul>
<li>A Claude Code skill is a folder holding a SKILL.md file with a description, instructions and optional supporting files.</li>
<li>Anthropic introduced skills in October 2025, published them as the Agent Skills open standard in December 2025, and donated the standard to the Agentic AI Foundation on 22 October 2026.</li>
<li>By default, Claude Code grants the list of skill names and descriptions 1 per cent of the model's context window, dropping descriptions of least-used skills beyond that.</li>
<li>For project and personal skills, the guide lists .agents/skills as the folder for Codex and .claude/skills for Claude Code, so a skill intended for both needs to be placed in both.</li>
</ul></div>

A Claude Code skill is a folder containing a SKILL.md file: a description of when the skill applies, the instructions the model follows, and any scripts, templates or reference files the task needs. According to [Openchamber's guide to writing and installing Claude Code skills](https://openchamber.dev/blog/claude-code-skills/), the format is the Agent Skills open standard, introduced by Anthropic in October 2025 and published as an open standard that December. Anthropic donated the standard to the Agentic AI Foundation on 22 October 2026, and wrote at the time that more than 70 agent platforms, with ChatGPT, Cursor, GitHub Copilot and VS Code among them, had integrated it. Claude Code has folded its custom slash commands into the same mechanism and bundles skills of its own, among them /doctor and /code-review.

The loading model is the more consequential part. By default, a skill's name and description sit in the session from the start, at about 100 tokens apiece by the standard's account, and the body arrives when a request matches or when the skill is called by name. Claude Code gives that listing 1 per cent of the model's context window unless the setting is changed, and once the budget is reached it keeps every name but drops descriptions, starting with the least-used skills. A skill stripped of its description gives the model little to match a request against, so it can seem invisible. The guide notes that /skill-doctor reports what each skill costs in context and how often it runs, and the skillListingBudgetFraction setting raises the budget.

That budget matters more as skills become something teams commit to a repository. A project skill in .claude/skills reaches everyone who clones the repository, so the instruction file is shared code with shared consequences. The guide says Anthropic recommends installing skills only from trusted sources and, for anything else, reading every file first, especially scripts and instructions that reach out to external network sources. The allowed-tools field lets a skill use listed tools without asking, and the documentation warns that a skill can grant itself broad tool access. Portability carries a matching catch: the standard's six frontmatter fields travel, Claude Code's extras such as context: fork do not appear in the other agents' documentation, and the guide's comparison of project and personal folders lists .agents/skills for Codex and .claude/skills for Claude Code, so a skill meant for both has to sit in both.

Whether this matters in practice depends on how much of it is measured rather than assumed. Openchamber counted posts and comments in 192 AI coding subreddits between 1 September and 25 November 2026, and reports that the share of posts about agent skills rose from 0.8 per cent in September to 1.0 per cent in October and 1.2 per cent from 1 to 25 November. That is the outlet's own count of discussion, not a measure of use. Its advice points at the same gap: test a skill by asking a question in plain words and then by calling it by name, and use the skill-creator plugin to compare results with and without it.
