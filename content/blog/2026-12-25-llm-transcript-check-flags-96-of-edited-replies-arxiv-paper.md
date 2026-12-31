---
title: "LLM transcript check flags 96% of edited replies, arXiv paper reports"
description: "A preprint by Fatih Bulut examines how far sampler settings can expose edited LLM transcripts without a signature, watermark, log or seed."
date: 2026-12-31T15:00:00Z
draft: false
author: "Zak and the True Work Office team"
categories: ["blog"]
tags: ["daily", "news", "genai"]
source_url: "https://arxiv.org/abs/2612.37918"
source_name: "arXiv"
structure: "research_digest"
faq:
  - q: "What does the seed check add beyond the token check?"
    a: >-
      It searches the sampler's 2^32 possible seeds for one that reproduces the
      reply exactly, and the paper reports that it rejects about seven in eight
      forged replies.
  - q: "Why can no text-based check reject a reply found by searching seeds?"
    a: >-
      Because such a reply is genuine model output, so the paper states that no
      check of the text can reject it; only a recorded seed or a signature
      removes the forger's choice among them.
---

![LLM transcript check flags 96% of edited replies, arXiv paper reports](/images/hero/2026-12-25-llm-transcript-check-flags-96-of-edited-replies-arxiv-paper.webp)

<div class="tldr" role="note"><strong>Key points</strong><ul>
<li>A verifier without a signature, watermark, log or recorded seed can test whether each token of a reply falls within the sampler's top-k and top-p candidate set.</li>
<li>Across five models the check flagged 96 per cent of 14,000 transcripts with edited replies and 4 of 10,000 genuine ones.</li>
<li>A seed-based check rejected about seven in eight forged replies, but a forger could still find a rule-breaking reply the model itself writes in 16 of 100 scenarios.</li>
<li>With top-p 0.7 and replies of at most 50 words, all replies that pass can be listed for Gemma-4-31B, and in 99 of its 100 scenarios none breaks the rule.</li>
</ul></div>

A preprint posted to arXiv on 22 December 2026 asks a narrow question. How much can be established about a chat transcript when there is no signature, no watermark, no log and no recorded seed? Fatih Bulut's [paper on checking LLM transcripts](https://arxiv.org/abs/2612.37918) sets out a verifier that works from three inputs only: the deployed open-weight model, the conversation itself, and the declared sampler settings.

The method rests on how a sampler picks the next token. At each step it draws from a short list of likely candidates, set by top-k and top-p. A verifier can then test whether every token in a reply belongs to that list, taking the preceding conversation as given. Across five models, the check flagged 96 per cent of 14,000 transcripts with edited replies. Of 10,000 genuine ones it flagged 4. The paper reports that it also applies to agent logs containing tool calls.

Two limits are stated plainly. The first is that a forger who has the model can still pass the check, so what the test catches is editing that ignores the sampler's constraints. The second is the false positive rate, which is small but measured rather than zero.

## A refund rule put to the test

In 100 scenarios a system prompt stated a business rule, such as a refund limit, and a customer asked for something it forbade. On Qwen3.6-35B at top-p 0.95, a forged reply granting the request passed in 37 of the 100. A second check searches the sampler's 2^32 seeds, about 4.3 billion, for one that reproduces the reply exactly, and it rejected roughly seven in eight forged replies. Yet a forger can search the same space for a rule-breaking reply the model itself writes. The paper reports finding one in 16 scenarios. Text like that is real model output, so no check of the text can reject it.

That last result reframes what transcript verification can promise. Evidence of tampering is achievable. Evidence of provenance is not, at least not from text alone. With a stricter sampler, top-p 0.7, and replies capped at 50 words, all replies that pass can be listed for Gemma-4-31B, and in 99 of its 100 scenarios none breaks the rule.

Whether organisations would accept those settings in exchange for verifiability is a separate question from whether the check works. What the paper does conclude: for a verifier able to reproduce the server's probabilities, a forger can only choose among replies the model itself would write. Only a recorded seed or a signature removes that choice.