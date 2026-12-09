---
title: "The cheap tokens that fill an agent bill"
description: "A production trace shows why discounted cache reads can dominate coding-agent costs, and why a shorter context is not always a free saving."
pubDate: 2026-12-10
---

A cached token can be cheap enough to ignore on a price card and expensive enough to dominate a long coding session. The distinction comes down to how often the agent reads the same context again.

A [study by William Nixon and colleagues](https://arxiv.org/abs/2612.11778) examines 3.7 months of traffic from FreeInference, a public inference service. Its trace covers roughly 12,000 reconstructed coding-agent sessions and 209 billion input tokens across 13 agent harnesses. Among requests that reported cache usage, cached input accounted for 97.4% of token volume and 72.9% of estimated API cost. The cost calculation applies one model's assumed prices to the trace; it is not a collection of customers' actual invoices.

That result makes the case for caching and complicates the sales pitch for ever larger context windows. Reuse saves the provider repeated computation and, when cached reads cost less than fresh input, saves the customer money on each reread. Yet a long prefix can be reread so many times that the discounted charge becomes the largest line in the modeled bill.

## The price of rereading

The authors' example prices are $10 per million uncached input tokens, $1 per million cached input tokens and $50 per million output tokens. At those rates, reading a million cached tokens costs a tenth as much as processing a million fresh ones. Read the cached material ten times, however, and the charges equal one fresh pass over the same volume. A real invoice depends on the provider's current rates, cache rules and actual token counts.

The median request in the trace carried roughly 129,000 input tokens, about 500 of them uncached. A session can contain dozens of model requests even when the person gives only a handful of instructions. The context moves through the loop repeatedly while tools run and results come back. Comparing agent plans by the price of a single prompt misses that repeated volume.

The traces also give a reason to value a generous cache. When the authors grouped requests by the time since the preceding request, the hit ratio was around 58% after a 15 to 30 minute gap and 18% beyond an hour. Provider retention patterns differed. A developer comparing services should therefore look at both the cached-token rate and the behavior of the cache across the pauses their work actually contains. An attractive discount on paper is worth less when the prefix has already been evicted.

## Shortening context has a cost too

One response is to remove old context more aggressively. That can reduce future cache reads, but changing earlier material can also invalidate a reusable prefix and require new processing. The researchers found that context mutations appeared in 56.4% of reconstructed sessions, even though they made up only 4% of transitions between steps. In their simulation with unlimited retention, mutations accounted for 62.5% of newly prefilled tokens.

The tradeoff runs both ways. The researchers modeled a reduction in context-pruning operations and allowed histories to grow. With a 15-minute retention time, eliminating reductions increased prefill and API cost by up to roughly 10% in their analysis. Longer context made cache misses more expensive and increased repeated reads. That is a result under their trace and assumptions, not a universal penalty for keeping history. It is also not evidence that deleting context preserves task quality: the paper models token and serving costs, not whether an agent still has the information needed to finish a task.

The provider faces a different bill. In a simulated cache, the authors found that 15 minutes minimized infrastructure cost under their assumed compute and memory prices. A day's retention brought prefill close to the simulated minimum but required 25.6 times the storage overhead of 15 minutes. The customer may prefer a longer-lived cache if it avoids fresh input charges; the provider must pay for memory holding prefixes that may never be used again. Pricing and retention rules decide how those costs are shared.

## What to compare

For an API-priced agent, the useful unit is a completed task with its full session attached. Record cached and uncached input, output, elapsed time and the work needed to review the result. Compare those across similar tasks and include pauses that resemble normal use. If an agent shortens context, check whether the resulting work remains correct before counting the lower token bill as a gain.

There are limits to the trace. It comes from one service and users who consented to research data collection; sessions were reconstructed from request histories rather than supplied consistently by clients. The researchers also lacked precise client-side tool latency. Its simulated prices and retention choices should not be treated as a quote from another provider.

A large context window gives an agent room to work. The recurring charge depends on how much of that room is occupied, how often it is reread, and whether the provider still has it cached when the next request arrives.
