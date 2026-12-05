---
title: "The half-price AI task has a particular definition"
description: "MiniMax M4 matches Kimi on one aggregate index at a lower measured task cost. A buyer still has to price their own workload."
pubDate: 2026-12-06
---

MiniMax M4 has made a credible case for being the cheaper choice on a difficult set of AI tasks. On December 5, [The Decoder reported](https://the-decoder.com/minimax-m4-ties-kimi-k3-1-pro-as-the-top-open-chinese-ai-model-while-cutting-task-costs-by-more-than-half/) that M4 and Kimi K3.1 Pro each scored 47 on the Artificial Analysis Intelligence Index, with a task cost of $1.74 for M4 and $3.68 for Kimi. That's a difference of about 53%.

The comparison is useful because it moves beyond the price of a million tokens. A model that charges less per token can still consume more tokens while answering. Cost per task combines the rate card with the amount of work the model does. But the task in this case belongs to the evaluator, not to the customer signing the invoice.

[Artificial Analysis's M4 page](https://artificialanalysis.ai/models/minimax-m4) describes its cost figure as a weighted average across its Intelligence Index evaluations. It calculates each evaluation's cost from input, cached input, cache writes, reasoning and answer-token prices, then divides by task count. The current index combines nine evaluations. A particular customer's mix of prompts, cache hits and output lengths may look quite different.

## Equal scores, different bills

The evaluator lists M4 at $0.80 per million input tokens and $3.10 per million output tokens. Its [Kimi page](https://artificialanalysis.ai/models/kimi-k3-1-pro) lists $2 and $10 respectively. The prices make M4 attractive, though the two models need not use the same number of tokens to complete a given job. Artificial Analysis reports 143 million output tokens for M4 across its index, compared with 113 million for Kimi. Those suite totals do not establish how much output either model will produce for an individual customer.

A simple hypothetical shows why the distinction matters. At the listed non-cached rates, one million input tokens and 100,000 output tokens cost $1.11 for M4 and $3 for Kimi. If M4 instead produced 500,000 output tokens for the same input volume, its charge would be $2.35. That is still less in this example, but the advantage has narrowed. Actual bills depend on token counts, cache terms, the provider and other applicable charges. No claim about observed use is hiding in that arithmetic.

The aggregate score has a similar limit. A 47 on a weighted index does not promise that the models make the same mistakes on a company's own records, code or documents. A buyer who cares about one category of failure can rationally prefer the more expensive model if it avoids enough costly review or rework. The index gives that buyer a reason to run a comparison, not a substitute for one.

## Portability changes the bargaining position

There is another difference behind the hosted prices. Artificial Analysis classifies Kimi K3.1 Pro as an open-weights model and links to its weights under the Kimi K3.1-Pro Licence. It currently labels M4 proprietary. The Decoder reports that MiniMax expects to release M4's weights after security reviews and has not disclosed a license. A plan to release weights is not the same as a present right to deploy them.

For a buyer with the resources to host a model, available weights create an outside option. That can be useful in negotiations with a provider, even if the buyer ultimately prefers a hosted service. The option has a cost: capacity, utilization and operations all enter the calculation. For a smaller customer, the hosted bill and the quality of the service may carry more weight than the theoretical ability to run a very large model independently.

MiniMax's lower measured task cost is a genuine competitive offer on the evaluator's workload. The next useful number for a buyer is the cost per accepted result on a representative sample, with failed attempts and review time counted alongside the API bill. A cheap first answer is worth less when someone has to pay to repair it.
