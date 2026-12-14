---
title: "The Price of a Reused AI Benchmark"
description: "Repeated model selection can make a benchmark look better without improving performance on new work. Here is how to budget for the missing test."
pubDate: 2026-12-15
column: "The AI Invoice"
---

A public benchmark gives a buyer a cheap way to compare AI systems. The same score can also guide a vendor's next release, and the release after that. As the number of choices grows, a rising score may tell the buyer less about performance on work the vendor has never seen. The buyer still pays for the calls, and also for checking the answers.

A [new paper by Mateusz Gniewkowski and colleagues](https://arxiv.org/abs/2612.18423) puts numbers on that problem. Its experiments are small and specific, not a measurement of the inflation in any commercial leaderboard. They are useful precisely because the authors can separate the score used to select a model from a test held back until selection is over.

## A score that rises on random answers

In one control, the researchers assigned labels by independent coin flips. A model could not learn a rule that predicts new labels better than chance. They repeatedly chose between the current model and a candidate using the same 32-example benchmark. After eight rounds, average benchmark accuracy rose from 48.93% to 57.13%. After 256 rounds it reached 64.26%, while independent test accuracy ended at 49.85%.

Each decision required only one bit of feedback: did the candidate beat the current model? The scores were averages over 64 paired runs. This is a deliberately artificial example, but it isolates a practical selection effect. A candidate can win by getting lucky on the particular examples used for selection. Keep the winner and repeat, and the reported score can rise without a corresponding gain on new examples.

The paper also tested more realistic classification tasks. An agent based on Qwen3.8-27B wrote classifier code over 16 rounds. Both experimental conditions received a fixed validation score; one also received scores from a fixed public test set. Each public test set contained 48 examples. Across 32 paired runs per task, giving the agent the public score widened the public-to-private accuracy gap by 2.60 to 8.51 percentage points on four of five tasks. On the fifth, both public and private scores improved by similar amounts. The result does not establish that public scores always mislead, or that the same gap applies to coding-agent benchmarks.

The distinction has a price. Suppose a team pays $1,000 for an evaluation and picks a tool whose public score promises 90 successful jobs out of 100. If its own distribution instead yields 80, it has ten additional jobs to inspect or redo. Those numbers are hypothetical; the paper did not estimate a ten-point commercial shortfall or a dollar loss. The arithmetic explains why the relevant bill includes human review and failure recovery, not just the subscription.

## Who pays for fresh evidence

A vendor has a reason to publish a comparable number. Buyers can compare alternatives, and a high score helps a good product earn attention. Repeated public feedback also makes the number convenient for choosing which variant to ship. A buyer who treats the final number as an untouched forecast bears the risk that selection has made it optimistic.

Independent tests cost money too. The paper's BANKING77 experiment compared repeated selection on 12 fixed examples with 12 new examples each round. Over 32 rounds, the latter used 384 distinct labeled examples. A stricter update rule on the original 12 reduced the average score gap, but accepted fewer changes. These are different uses of a limited labeling budget, not a free correction.

Synthetic examples can make refreshes cheaper, but their distribution is another choice. In the paper's experiments, fresh synthetic batches reduced the gap against a separate test from the same generator. Improvements did not consistently carry over to real test data: with the code-writing agent, all five confidence intervals for the real-test accuracy change included zero. A synthetic test that repeats its generator's blind spots can look fresh while missing the buyer's actual cases.

## A buying rule

Use public scores to form a shortlist, then reserve examples drawn from the work the team actually needs done. Keep a final set out of model and prompt selection until the comparison is finished. Record how many variants were tried, and count review time and failed jobs alongside API spending. When the work changes, budget for new cases rather than quietly recycling the same small set forever.

The amount of testing should follow the cost of an error. A personal drafting assistant may need only a modest check; a system processing sensitive financial documents deserves a larger, carefully reviewed sample. Neither buyer needs to assume every published score is inflated. Both should know whether the score was also used to choose the winner.
