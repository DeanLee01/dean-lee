---
title: "The Cost of Replaying an Expired AI Batch"
description: "A discounted batch can still leave completed work to reconcile. The retry decision depends on which requests returned and what each duplicate costs."
pubDate: 2026-12-31
column: "The AI Invoice"
---

A nightly classification job submits 10,000 requests at half the synchronous API price. By the time its processing window ends, 9,000 have succeeded. If the team resubmits the entire file, it pays to run those 9,000 requests again as well as the 1,000 still needed.

Those counts are illustrative, not a measurement of an actual batch. They show why a discount is only one part of the cost of asynchronous work. OpenAI's [Batch API documentation](https://platform.openai.com/docs/guides/batch) says batches have a 24-hour completion window and a 50% discount compared with synchronous APIs. When a batch expires, completed responses remain available, unfinished requests are cancelled, and completed requests are billed.

## The retry changes the discount

Suppose each request would cost one cent synchronously, with identical token usage on every attempt. All 10,000 synchronous requests would cost $100. At half price, the 9,000 completed batch requests cost $45. Retrying only the remaining 1,000 at the same batch rate would add $5, for a $50 total if they all complete.

Resubmitting all 10,000 at the batch rate instead adds $50, for a total of $95 if the second submission completes. The discount against the $100 synchronous baseline falls from $50 to $5. If the missing 1,000 have a near-term deadline and are retried synchronously, their $10 cost brings the total to $55. This example excludes storage, engineering time, other failures and differences in token usage.

There is also an important timing constraint: another batch has its own completion window. A retry at the discounted rate may be inexpensive, yet unsuitable when a report is due before that window ends. The decision needs a deadline as well as a unit price.

## Keep an inventory of results

OpenAI says output lines may arrive in a different order from input lines and recommends matching them with `custom_id`. Successful responses go in an output file; failed requests have error information in an error file. A retry process can compare those identifiers with the submitted set, keep the results already received, and send only unresolved work again.

A completed API response is not automatically a correct classification. Applications should separately mark responses that need review or failed their own validation. Whether to retry those is a quality decision; the expired-batch accounting above only concerns work without a successful response.

For a real job, record per-request identifiers, the actual token cost and final disposition. Test the reconciliation against a small set where some results are missing and outputs arrive out of order. Once the retry set is correct, compare the cost and deadline of another batch with a synchronous run for the remainder.
