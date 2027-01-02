---
title: "When a Twelve-Hour Prompt Cache Pays for Itself"
description: "A longer cache lifetime costs more to write. The payoff depends on how often a shorter entry needs to be written again."
pubDate: 2027-01-03
column: "The AI Invoice"
---

A prompt used every few hours may be stable enough to cache and still expensive to keep rewriting. OpenAI's Responses API gives supported newer models a choice between a 30-minute and a 12-hour minimum cache lifetime. The longer write costs twice as much, so the cheapest choice depends on how often the shorter entry would need another write.

[OpenAI's prompt-caching guide](https://platform.openai.com/docs/guides/prompt-caching) lists a 30-minute write at 1.25 times the ordinary input-token rate and a 12-hour write at 2.5 times that rate. Those are total write rates, not fees added to ordinary input. Both lifetimes have the same model-specific read rate. For GPT-5.6 and later, the guide describes these controls through `prompt_cache_options.ttl` in the Responses API; earlier models use different retention settings.

## Count writes, not hours alone

Take a fixed, cache-eligible prefix with an ordinary input cost of one unit per use. Assume the same cached-read rate for either option and that every read in the comparison finds a matching entry. Output and changing input cost the same under both choices, so leave them out.

If a 30-minute entry needs one write, it costs 1.25 units before reads. A 12-hour entry costs 2.5 units before reads. At two 30-minute writes, the write costs are equal. At three, the short option costs 3.75 units, or 1.25 units more than the single long write. The number of reads cancels in this simplified comparison because the rate is the same.

That arithmetic is a comparison of observed write patterns, not a promise that three requests will require three writes. OpenAI says a 30-minute read refreshes coverage to at least 30 minutes after the read. A stream of requests within that window can therefore keep the short entry eligible. The provider may also retain entries beyond the stated minimum, so a gap longer than 30 minutes does not prove another write will be required.

## Where the savings disappear

A cache hit requires a matching prefix. A changed tool definition or earlier instruction can prevent later content from matching the existing entry. Paying for a longer lifetime cannot make a changed prefix match. OpenAI also says minimum lifetime governs eligibility for read pricing; it does not guarantee reuse of stored tensors or lower latency on every request.

For supported models, explicit breakpoints can separate a stable shared prefix from a changing tail. A request can also assign different lifetimes to selected breakpoints. The placement matters: the guide says a breakpoint covers the entire prefix before it, and overlapping writes in one request bill each token once at the longest selected lifetime covering it. Putting a 12-hour breakpoint after a volatile section can make more of the prompt carry the expensive write rate.

Changing the lifetime after the fact has a cost. OpenAI says upgrading valid 30-minute coverage to 12 hours creates a new 12-hour write for those tokens, without credit for the earlier write. If the longer lifetime is the likely choice, decide before the first write rather than assuming an upgrade only pays the difference.

## Measure the workload

Group requests by the prefix that should stay unchanged. Compare cache reads and writes over the actual usage pattern, including idle gaps and changes to instructions or tools. Run the calculation in dollars using the chosen model's current rates, and include the input that remains uncached. The 12-hour option is most attractive when it replaces more than two short writes for the same tokens within its coverage; a frequently refreshed short entry can cost less.
