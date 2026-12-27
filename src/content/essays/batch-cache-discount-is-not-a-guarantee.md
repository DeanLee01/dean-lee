---
title: "The Batch Cache Discount Is Not a Guarantee"
description: "Anthropic's batch and prompt-cache discounts can stack, but their combined value depends on how often a shared prefix is written again."
pubDate: 2026-12-28
column: "The AI Invoice"
---

A batch job that processes thousands of documents can share a long instruction prefix across every request. The attraction is obvious: send the work asynchronously at a discount, then pay a lower rate each time the prefix is read from cache. The budget depends on how many times the prefix has to be written in the first place.

Anthropic's [Message Batches documentation](https://platform.claude.com/docs/en/build-with-claude/batch-processing) says the batch and prompt-caching discounts can stack. It also says requests can run concurrently and in any order, so cache hits are best effort. The company reports that users typically see hit rates between 30% and 98%, depending on traffic. That is a provider-reported range, not a forecast for a particular queue.

The difference between its endpoints can be large enough to change the budget. It can also make a longer cache lifetime worth buying. Neither result is visible in a single batch-discount percentage.

## What a shared prefix costs

Consider a hypothetical batch of 1,000 requests using Claude Sonnet 5.6. Each request has the same 20,000-token cacheable prefix. Assume for the calculation that every prefix is billed as either a full write or a full read, with no partial hits, and ignore the rest of each request. This is a pricing illustration, not a measurement of a live batch.

Anthropic's [published pricing](https://platform.claude.com/docs/en/about-claude/pricing) lists standard input at $2 per million tokens, five-minute cache writes at $2.50, one-hour writes at $4, and reads at $0.10. Batch usage is charged at half standard rates, including the cache multipliers. For the 20 million prefix tokens in this example, uncached batch input would cost $20.

| Cache result | Five-minute writes | One-hour writes | Uncached batch input |
| --- | ---: | ---: | ---: |
| 30% of prefix tokens read, 70% written | $17.80 | $28.30 | $20.00 |
| 98% of prefix tokens read, 2% written | $1.48 | $1.78 | $20.00 |

At a 30% read share, the five-minute option still saves $2.20 on those input tokens. The one-hour option costs $8.30 more than sending the same prefix without caching. At 98%, both options are inexpensive. Output tokens, document-specific input, tool use, retries and any other applicable charges are outside this calculation.

These percentages are illustrative token shares. Anthropic's reported range describes cache hit rates, and it does not establish this batch's write count or guarantee that the same percentage of tokens would be billed as reads. Actual partial hits and request sizes can produce a different bill.

## Paying for a longer window

The one-hour write is more expensive, but it can cover gaps that would otherwise require another five-minute write. Anthropic recommends considering the longer duration for batches that take more than five minutes. A queue with many repeated prefixes and long gaps may justify the premium; a short, dense batch may not need it.

For this model and these prices, the one-hour option beats the five-minute option only if its higher read share compensates for the larger write charge. If the five-minute setup achieves a 60% prefix-token read share, its modeled prefix bill is $10.60. The one-hour setup needs a read share above roughly 75.4% to come in lower. Those are break-even arithmetic, not expected hit rates.

Concurrency creates another wrinkle. Identical requests can start before an earlier request has populated the cache. The batch documentation says hits are best effort and that `max_tokens: 0` cache pre-warming is not supported inside a batch. Submitting a batch therefore does not guarantee a single write followed by a neat run of reads.

A practical trial can separate the choices. Run representative batches with identical prefixes and record cache-write and cache-read token counts, total cost, completion time and output acceptance. Compare five-minute and one-hour configurations against uncached batch pricing. If the queue can tolerate waiting, include that delay in the decision; Anthropic processes batches asynchronously, so a cheap result that misses the operational deadline may need an expensive fallback.

For this example, the budget line to watch is the number of prefix tokens written, not the number of requests submitted. A team can use the measured write and read volumes from its own jobs to choose the duration and estimate the next invoice.
