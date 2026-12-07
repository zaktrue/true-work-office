---
title: "Anthropic lets firms keep Mythos logs in their own cloud"
description: "Anthropic is letting enterprise Mythos and Fable users keep their retained prompts and responses in cloud storage they control."
date: 2026-12-07T15:00:00Z
draft: false
author: "Zak and the True Work Office team"
categories: ["blog"]
tags: ["daily", "news", "ai-industry"]
source_url: "https://www.engadget.com/2325684/anthropic-softens-its-data-retention-policy-for-mythos-and-fable-model-use/"
source_name: "Engadget"
structure: "milestone_release"
faq:
  - q: "Does the change remove the 30-day retention requirement?"
    a: >-
      No, according to the reports. Engadget, citing Bloomberg, says the
      30-day period remains. The change concerns where the material is
      stored, with enterprise customers able to use cloud storage they
      control.
  - q: "How does Anthropic monitor misuse without holding the data?"
    a: >-
      Anthropic's automated software scans the data held in the customer's
      cloud storage, reportedly every 15 minutes according to reports of the
      Bloomberg interview. If a scan flags a concern, the customer is
      notified and Anthropic receives only an alert. Anthropic says its
      staff cannot see the underlying prompts and responses.
---

![Anthropic lets firms keep Mythos logs in their own cloud](/images/hero/2026-11-30-anthropic-lets-firms-store-mythos-logs-locally-under-safegua.webp)

<div class="tldr" role="note"><strong>Key points</strong><ul>
<li>Enterprise Mythos and Fable customers must still retain prompts and responses for 30 days, according to reports of Bloomberg's story, but may store them in cloud storage they control.</li>
<li>Oversight under Enterprise Frontier Safeguards relies on automated scans and alerts. Anthropic says its staff cannot see the underlying prompts and responses, and the company receives only an alert.</li>
<li>The revision follows an original requirement that was unpopular with enterprise customers, and a zero-retention approach OpenAI previewed in August.</li>
<li>The change was reported on 23 November, with an early (public beta) version rolling out to eligible business customers at that point.</li>
</ul></div>

Anthropic is changing where enterprise records sit when organisations use its Mythos and Fable models. According to the reports, the retention period itself has not changed. Prompts and responses must still be kept for 30 days, a condition introduced when version 5 of the models launched in June to support misuse monitoring. What has shifted is custody. According to [Engadget's account of the retention change](https://www.engadget.com/2325684/anthropic-softens-its-data-retention-policy-for-mythos-and-fable-model-use/), published on 23 November and citing Bloomberg, the company had begun rolling out an early version of a system that lets business customers hold that material themselves under Enterprise Frontier Safeguards instead of storing it with Anthropic. Anthropic's own announcement the same day describes a public beta for eligible customers, with the data written to cloud storage in the customer's own account.

That relocation matters, because it reframes who carries the privacy risk. Under the original policy, Anthropic itself retained the 30 days of prompts and responses on its own platform. Customer custody reverses the arrangement. Engadget reports that Jon Turow, Anthropic's head of safeguards for Mythos and Fable, described the monitoring to Bloomberg. According to reports of that interview, Anthropic's software scans the stored data automatically, reportedly every 15 minutes, for signs of potential cyberattacks. Engadget's own summary describes occasional 15-minute checks, while other outlets give 15 minutes as the interval between scans. When a scan flags a concern, the customer is notified and Anthropic receives only an alert. Anthropic says its staff cannot see the underlying prompts and responses. Oversight remains.

## Why customer custody changes the bargain

The pressure behind the move is commercial as well as principled. The original requirement was not popular with enterprise customers, and OpenAI previewed its own zero-retention approach in August. A strict storage rule can create a business risk. By letting customers store the material, Anthropic keeps a monitoring window without insisting on holding the data itself. The compromise admits that governance has to survive contact with procurement.

## What would make it stick

The practical test is how legible the safeguards turn out to be. Customers and the wider public need to know what triggers an alert, what the automated scans can actually examine, how false positives are handled, and whether Anthropic or an independent auditor can verify compliance across different customer infrastructures. The policy will matter if those operational details are specified, tested and open to scrutiny. Custody moving on paper is not enough.
