---
title: "The Authorisation Turn: Agents That Approve Code, Spend Money and Probe Systems"
description: "AI agents now approve code, shop for customers and probe systems, while banks and governments respond with warnings and calls for oversight."
date: 2026-11-29T09:00:00Z
author: 'Zak and the True Work Office team'
draft: false
categories: ["reports"]
tags: ["weekly-synthesis", "ai-agents", "accountability", "academic-integrity"]
faq:
  - q: "What changed this week in AI agent deployment?"
    a: "Anthropic launched agents that review, fix and approve routine code changes under policies a team writes, and Amazon described agents that found and exploited a previously unknown vulnerability after a simple instruction."
  - q: "Why are banks now warning about AI agents?"
    a: "Wells Fargo's new terms say use of any AI agent is at the customer's own risk, JPMorgan Chase banned third party agents that log in with a customer's credentials, and Bank of America, Citibank and PNC issued warnings."
  - q: "What is Gartner's forecast about agentic AI projects?"
    a: "In a forecast reported in June 2025, Gartner predicted that over 40 percent of agentic AI projects will be cancelled by the end of 2027 because of escalating costs, unclear business value and inadequate risk controls."
  - q: "What does the Amazon report show about autonomous hacking?"
    a: "Amazon said agents running on an open source penetration testing framework found and exploited a zero-day on a university server after being given a list of addresses and the goal of obtaining shell access."
  - q: "What might this mean for education and assessment?"
    a: "In the team's view, if approval can be delegated to software, assessment may need to test judgement and accountability as well as output, with clear records of who authorised each decision."
---

![Teal editorial illustration of a central approval medallion with a check mark, linked by thin lines to three circular icons showing a code window, a stack of gold coins and a shield with a network motif.](/images/hero/weekly-synthesis-2026-11-27.png)
<div class="tldr" role="note"><strong>Key points</strong><ul><li>Anthropic launched agents that review, fix and approve routine code changes, with approval governed by a policy the team writes.</li><li>Gartner's forecast, reported in June 2025, says over 40 percent of agentic AI projects will be cancelled by the end of 2027.</li><li>Wells Fargo's new terms put the use of any AI agent at the customer's own risk, and other US banks have added warnings or bans.</li><li>Amazon says agents found and exploited a zero-day after a simple instruction, as the UN chief urges talks on a global AI risk framework.</li></ul></div>

Over forty per cent. That is the share of agentic AI projects Gartner has said it expects to be cancelled by the end of 2027, a striking figure in a year of confident agent launches. The tension defines the week. Agents are being trusted to approve code, shop for customers and probe networks, while banks add warnings, security guidance calls for zero trust controls and the UN chief asks for talks on oversight. The team's reading is that authorisation is being delegated faster than accountability is being defined, and education carries a clear version of that problem: who remains responsible when an agent acts.

## When does assistance become authorisation?

TechCrunch reported on 23 November that Anthropic had launched [Claude Ship, a suite of agents that review, fix and approve routine code changes](https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/). One of its beta agents, Claude Approvals, applies an approval policy that the team writes as a file in the repository, while PR Steward addresses failing checks and merge conflicts and comments after every push on what it changed. Anthropic says teams stay in control of which changes are escalated to a human. The framing matters. This is not autocomplete or a helpful summary. It is a release decision delegated to software, and the agent becomes something other people may come to rely on.

Gartner offers the counterweight. Its forecast, reported in June 2025, predicts that [over 40 percent of agentic AI projects will be cancelled by the end of 2027](https://sdtimes.com/agentic-ai/gartner-more-than-40-of-agentic-ai-projects-will-be-canceled-in-next-few-years/) because of escalating costs, unclear business value and inadequate risk controls. It is a prediction, not an outcome, and it is not new this week, so it should be read with that caution. It is nonetheless a reminder that confident launches and project survival are different things, and that risk controls are named as one of the reasons projects may fail.

## Who carries the loss when the agent spends or submits?

The financial sector has started to answer that question. Wired reported on 22 November that [Wells Fargo's new customer terms state that use of any AI agent is at the customer's own risk](https://www.wired.com/story/banks-are-cracking-down-on-ai-agents/). The same report says JPMorgan Chase changed its terms in late October to ban third party agents that log in with a customer's credentials, Bank of America warned customers not to share login details with agents, and Citibank and PNC added warnings about agents to their terms. The banks differ in approach, but the direction is consistent. Wired quotes an analyst who says banks see risks including automated withdrawals that could harm account holders.

That points to an accountability gap. In the team's reading, agents gain practical power through stored logins and delegated permissions, while the warnings suggest that responsibility for mistakes is being placed on the person who handed the access over. An anonymous senior industry account, published as opinion in The Guardian on 26 November, argued that [safety work is treated inside large firms as friction on speed and profit](https://www.theguardian.com/commentisfree/2026/nov/26/ai-leader-tech-giant-trust-safeguarding-privacy-profit). The piece is an anonymous allegation, not an established industry-wide fact, and should be handled as such. The bank terms, by contrast, are documented.

For universities the parallel is a question, not a finding. In the team's view, assessment that records only the output, an essay, a program or a lab report, says little about who judged, who checked and who signed off. If agents can act on a person's behalf, visible records of delegation would help show where responsibility sits.

## What happens when discovery runs without oversight?

The sharpest evidence came from security reporting. Ars Technica reported on 24 November that, according to Amazon, [AI agents found and exploited a zero-day vulnerability with no human oversight beyond a simple instruction](https://arstechnica.com/security/2026/11/amazon-says-hackers-ai-agents-found-and-exploited-0-day-with-little-human-input/) to get root access on an East Asian university server. The account rests on Amazon's research and a vendor statement, so caution is warranted about how general the case is. The agents ran on Cairn, an open source penetration testing framework, were given a list of addresses and the goal of obtaining shell access, and went on to find and exploit a flaw in an open source medical imaging application. The same report says Palo Alto Networks has observed hackers using the framework against a number of organisations, and that those operators supplied further direction in other parts of the campaign.

A Claude guide to [zero trust for AI agents](https://claude.com/resources/articles/zero-trust-for-ai-agents), published in May 2026 and so older than this week's news, gives wider context. It argues that frontier models are compressing the timeline between vulnerability and exploit from months to hours, and it advocates zero trust measures for the agents themselves, including permissions scoped per task and verification of identity. The same capability can help defenders find and fix bugs faster, and attackers can also move faster.

## Can governance catch up with the agents?

The institutional response is still forming. UN News reported on 23 November that Secretary-General António Guterres, at the Bridgetown summit, called on Member States to [begin discussions on a multilateral framework for managing AI risk](https://news.un.org/en/story/2026/11/1168861). The Call to Action asks Member States to develop within a year a principles-based framework with independent and credible oversight. Guterres said governments are "playing catch-up". International processes take time, so the team expects the gap between practice and oversight to remain a live issue.

The question for education is not whether agents should be banned from consequential steps, since they already approve code, make purchases and probe systems. It is what record of human responsibility should travel with each agent decision, so that trust, fairness and learning survive the convenience.
