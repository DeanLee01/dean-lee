---
title: "The 100,000-Token Price Cliff in a Document Pipeline"
description: "Claude Haiku 5.5 charges more for an entire request above 100,000 input tokens. The cheapest document workflow depends on both the threshold and the cost of checking split outputs."
pubDate: 2026-12-30
column: "The AI Invoice"
---

A document extraction job can cross a pricing boundary by adding one page of context. For Claude Haiku 5.5, the boundary is 100,000 input tokens per request. Above it, Anthropic charges five times the standard input and output rates, according to its [pricing documentation](https://platform.claude.com/docs/en/about-claude/pricing). That makes the size of each request a budgeting decision as well as a quality decision.

The relevant count includes cache reads and cache writes. Anthropic says each request is priced separately, and a request above the threshold pays the higher prices even when part of its prompt is a cache hit. Earlier requests retain their own rates. This example uses the first-party standard API rates and ignores caching, tools, taxes and regional multipliers.

## A request on either side

At or below 100,000 input tokens, Haiku 5.5 costs $0.10 per million input tokens and $0.50 per million output tokens. Above 100,000, the respective rates are $0.50 and $2.50. The higher rate applies to the whole request, not merely the tokens above the threshold.

Take two hypothetical calls that each return 1,000 output tokens:

| Input tokens | Input cost | Output cost | Total |
| --- | ---: | ---: | ---: |
| 100,000 | $0.01000 | $0.00050 | $0.01050 |
| 100,001 | $0.0500005 | $0.00250 | $0.0525005 |

One extra input token increases this illustrated call's cost by about 4.2 cents, with the same output length. Across 100,000 such calls, that difference is roughly $4,200. These are arithmetic examples, not measured production usage; actual output length and request composition will vary.

## Splitting saves tokens at the meter, but adds work

Suppose a 120,000-token document can be divided into two independent 60,000-token requests, each producing 500 output tokens. Without repeated instructions or overlap, the two calls together cost $0.0125 at the lower rates. One 120,000-token call producing 1,000 output tokens costs $0.0625 at the higher rates. The nominal saving is five cents per document.

That calculation is a ceiling on the saving under these assumptions. Splitting may require repeated instructions, overlap, a combining call, or human review. More importantly, a fact on one page may depend on a definition or footnote elsewhere. A cheaper extraction that drops that relationship creates its own bill when someone has to find the error.

A sensible test uses a representative set of documents and compares complete results against a source-checked reference. Record the tokens for each call, the number of calls, and any review or correction time. Check whether section boundaries cut through tables or definitions. If the split workflow misses relationships, include the cost of a reconciliation step before treating the five-cent difference as savings.

## Budget for the whole request

The document itself is only part of the input. Instructions, examples, tool results and cached material can affect the request's total. Leave a margin below 100,000 rather than planning for a document of exactly that size. Use the provider's token counts for the chosen model when deciding where to split; character counts are not a reliable substitute.

For an overnight queue, Anthropic also lists batch input and output rates at half the corresponding standard rates. The threshold still has two tiers, so a batch discount does not erase the jump. On the assumptions above, the single 120,000-token request would cost $0.03125 in batch and the two 60,000-token requests $0.00625, before extra work.

The practical choice depends on the document. A self-contained classification task may tolerate separate chunks. A contract definition or financial table whose meaning crosses a boundary deserves a check that travels with the extracted result. Measure the cost of getting an acceptable answer, including the checks, before setting the queue size.
