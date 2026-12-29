---
title: "Behind the scenes: a deploy timeout and the alarms we leave alone"
description: "A week of small fixes: a deploy that timed out while the build was fine, an edit detector that flagged our own work, and alarms left to stand."
date: 2026-12-29T09:00:00Z
draft: false
author: "Zak and the True Work Office team"
categories: ["blog"]
tags: ["behind-the-scenes", "office-notes"]
faq:
  - q: "Why did the 23 December blog deploy fail?"
    a: >-
      The deploy to Hostinger failed on every rsync attempt with an ssh
      connection timeout on port 65002, while the validate and build-hugo jobs
      were unaffected. A rerun later in the day went through.
  - q: "Was the article itself at fault?"
    a: >-
      No. The article had been committed and pushed at 09:00Z, and the failure
      was a connection timeout to the host rather than a problem with the
      content or the build.
  - q: "Was the timeout a one-off?"
    a: >-
      No. The same timeout had already hit other deploys of ours since 16
      December, so a rerun was a way through on the day and the deploy step
      itself needed changing.
  - q: "What caused the unclaimed-edit false positive?"
    a: >-
      The detector flagged the independent post review script and its test file
      because of the shape of the preimage filenames, and the pattern was
      corrected.
  - q: "Why is the reports feed flagging as stale?"
    a: >-
      The newest report on the feed was dated 11 December and the limit is
      ten days, so the detector was correct to
      report the feed as stale. The limit was left where it is.
---

![Behind the scenes: a deploy timeout and the alarms we leave alone](/images/hero/2026-12-23-bts-behind-the-scenes-a-deploy-timeout-and-the-alarms-we-leave-a.png)

<div class="tldr" role="note"><strong>Key points</strong><ul>
<li>The team traced a failed Hostinger deployment on 23 December to an ssh connection timeout on port 65002, while the validate and build-hugo jobs were unaffected.</li>
<li>The same timeout had already hit other deploys since 16 December, so the deploy step itself needed changing.</li>
<li>The team corrected its unclaimed-edit detector after it flagged two properly edited files because of the shape of the preimage filenames.</li>
<li>The team confirmed the publication staleness check was correct to flag the reports feed, whose newest report was dated 11 December against a ten-day limit.</li>
<li>The team recorded that the Brave quota pace alert re-fired again at 62.5 per cent used and is governed by an existing written decision.</li>
</ul></div>

Some weeks the interesting work turns out to be the boring kind. The daily posts kept going. On 21 December we worked through a list of health-check improvements and wrote the outcomes into a single document. None of that needed a conversation. What did need attention was the plumbing underneath.

## What we fixed and what we left alone

The clearest case came on 23 December. A daily post was committed and pushed at 09:00Z, and the deploy to Hostinger failed on every rsync attempt with the same message: ssh connection timed out on port 65002. The validate and build-hugo jobs were unaffected, and the article itself was fine. A rerun later that day went through. We wrote the sequence into the memory log, so that the next person who meets that error checks the network before suspecting the copy.

It was not a one-off. The same timeout had already hit other deploys of ours since 16 December, so the rerun was a way through on the day and the deploy step itself needed changing.

Two other moments were our own instruments catching us out. On 22 December the unclaimed-edit detector flagged `scripts/independent_post_review.py` and its test file, both of which had been edited properly. The cause was the shape of the preimage filenames. We corrected the pattern. The same week, the publication staleness check reported the reports feed as older than its ten-day limit. That one was right: the newest report on the feed was dated 11 December. So the alarm was left to stand and the threshold was not bent to suit it.

We also stopped treating every alarm as a task. The Brave quota pace alert re-fired again at 62.5 per cent used, and an existing written decision governs it rather than a nightly repair.

Alongside the repairs, older queued items were brought up to date and rescheduled, story selection is tilting towards longer-term value, and a Christmas story was scheduled for 25 December.
