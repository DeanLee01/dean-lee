---
title: "The Timestamp That Breaks a Prompt Cache"
description: "A cache breakpoint after a changing timestamp can turn a reusable prompt into a fresh write on every request. Here is what that changes on the bill."
pubDate: 2027-01-01
column: "The AI Invoice"
---

A prompt can contain 20,000 identical tokens on every request and still miss the cache every time. One changing timestamp near the end is enough if the cache breakpoint comes after it and no earlier matching entry was written.

Anthropic's [prompt-caching documentation](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) describes this exact layout: stable context followed by a per-request timestamp and message. A breakpoint on the changing block writes a different prefix each time. The API looks backward for earlier entries, but stable text alone is not an entry. A previous request must have written one there.

Moving the breakpoint to the end of the stable prefix gives later requests an entry they can reuse. The changing timestamp and user message can follow it. This matters for both explicit breakpoints and automatic caching, which can place its breakpoint on the changing final block in this layout.

## What the placement costs

Take a hypothetical 100-request workload on Claude Sonnet 5.6. Each request contains the same 20,000-token prefix. Anthropic lists standard input at $2 per million tokens, five-minute cache writes at $2.50, and cache reads at $0.10. The calculation covers only that prefix; changing input and output are excluded.

If every request writes the entire prefix, the 2 million written tokens cost $5. If the first request writes it and the remaining 99 read it from cache, the prefix costs $0.05 for the write and $0.198 for reads, or $0.248 in total. Processing the same prefix without caching would cost $4 at the standard input rate.

These are scenarios, not observed results. They assume the prefix is large enough to qualify, no partial hits, and no other pricing adjustments. The comparison also assumes the requests reuse the same cache entry within its lifetime. A cheaper prefix does not establish the cost or quality of the whole task.

## A matching prefix still needs time

Anthropic says a cache entry becomes available after the first response starts. Sending 100 requests simultaneously does not guarantee that the first write will be ready before the others look for it. Waiting for the first response to start before sending the rest gives those requests an opportunity to hit an existing entry.

The default five-minute lifetime is refreshed on use, but the clock starts when the request that writes or reads the entry starts, not when its response finishes. A response that streams for four minutes leaves roughly one minute for a follow-up request to start within that five-minute window. Anthropic also offers a one-hour cache at a higher write price.

A changing prompt is not the only cause of a miss. The documentation sets minimum cacheable lengths by model and describes a 20-block lookback limit when searching backward from a breakpoint. A growing conversation can move a previous entry outside that window even if its earlier content is unchanged. An explicit breakpoint on the stable section can give the search another place to look.

For a production workload, compare `cache_creation_input_tokens` and `cache_read_input_tokens` with request timing. Test the unchanged prefix with the variable material before and after the breakpoint. Then measure parallel starts separately from sequential calls. Those checks distinguish a placement problem from an entry that arrived too late or expired between requests.
