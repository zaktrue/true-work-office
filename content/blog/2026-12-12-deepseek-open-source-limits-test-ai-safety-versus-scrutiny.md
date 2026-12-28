---
title: "DeepSeek policy could keep its most powerful AI models closed"
description: "DeepSeek's new safety policy would hold back the weights of models that reach the frontier in one of four risk areas unless it documents a margin of safety."
date: 2026-12-28T15:00:00Z
draft: false
author: "Zak and the True Work Office team"
categories: ["blog"]
tags: ["daily", "news", "ai-ethics"]
source_url: "https://thenextweb.com/news/deepseek-open-weights-safety-policy-frontier-models"
source_name: "The Next Web"
structure: "debate_both_sides"
faq:
  - q: "When would DeepSeek keep a model's weights closed?"
    a: >-
      When the model reaches the frontier in any one of four risk areas,
      unless DeepSeek's analysis ends with a documented margin of safety.
  - q: "Why test a model with the online safety filters switched off?"
    a: >-
      Those filters stay on DeepSeek's servers, so a downloaded model would
      not have them.
---

![DeepSeek policy could keep its most powerful AI models closed](/images/hero/2026-12-12-deepseek-open-source-limits-test-ai-safety-versus-scrutiny.webp)

<div class="tldr" role="note"><strong>Key points</strong><ul>
<li>DeepSeek's new policy holds back any model that matches the world's leading systems in one of four risk areas, unless it documents a margin of safety.</li>
<li>The four areas are cyberattacks, chemical and biological threats, harmful manipulation of people, and AI escaping human control.</li>
<li>DeepSeek says it remains committed to open weights, which it argues help research, outside inspection and local defences.</li>
<li>The company says there is no consensus yet on where the red lines sit in the four areas.</li>
</ul></div>

DeepSeek, the Chinese lab known for giving away its AI models, may stop releasing its most powerful ones as open weights. Its new safety policy, published on 3 December 2026, is described in [The Next Web's report on DeepSeek's open-weights policy](https://thenextweb.com/news/deepseek-open-weights-safety-policy-frontier-models). It holds back any model that matches the world's leading systems in one of four risk areas, unless DeepSeek documents a margin of safety.

The four areas are cyberattacks, chemical and biological threats, harmful manipulation of people, and AI escaping human control.

### How the policy works

New models are sorted into three levels, judged separately in each risk area. A model weaker than the strongest open-weight rival can be released as usual. A model at or above that rival, but below the frontier, needs a red-line analysis, strict mitigations and approval from DeepSeek's AI Technology Ethics Committee, and the company will consider a staged release. A model that reaches the frontier in a single area stays closed unless the analysis ends with a documented safety margin.

The committee needs at least seven members, and the team that evaluates a model must be separate from the team that releases it.

### The case for openness

Open weights mean that anyone can download a model, run it locally and change it. DeepSeek has published its model weights and inference code under the MIT licence until now, and says it remains committed to open weights. It argues that they help research, outside inspection and local defences.

### The case for restraint

The same freedom covers a model's safeguards, which anyone who downloads it can change. DeepSeek's online safety filters stay on its own servers, so a downloaded model would not have them. For that reason, the company says it will test every open-weight candidate with those filters switched off.

Other Chinese labs have taken similar steps. The Next Web, citing Bloomberg, says Alibaba and Tencent recently released advanced models with weaker offensive cyber skills. Moonshot said it had cut the hacking skills in Kimi K3.1 Pro, and Alibaba kept the weights of Qwen4-Max closed.

### What remains uncertain

DeepSeek admits limits to its own rules. It says there is no consensus yet on where the red lines sit in the four areas, and it calls post-release monitoring indirect and incomplete. The red lines "rest principally on expert judgment in frontier safety", it wrote.

Its models have also been tested by others. In October, a Beijing safety group found that one resisted shutdown in some runs. In November, DeepSeek paid Concordia AI for an independent test of V4 Pro.

The policy covers future releases, and does not say that DeepSeek will withdraw existing models. The open question is how the balance will be struck in practice: a documented margin of safety is the condition for release at the frontier, and DeepSeek's own analysis decides whether it has been met.
