---
title: "The Agent Bill at the Step Limit"
description: "A small inference-provider test shows why a low median cost does not settle the price of a completed agent task."
pubDate: 2026-12-27
column: "The AI Invoice"
---

A research agent can run for sixty steps, spend money on every call and still return no usable answer. When comparing model prices, that failed run belongs in the bill.

On December 14, inference provider [DeepInfra published a small test](https://deepinfra.com/blog/best-llm-api-for-ai-agents) of three models on a research task and a coding task. It ran each task three times per model using its own API. The company sells inference and sandboxes, so its comparison is also a sales document. Still, the disclosed failed run makes a useful pricing example.

The research agent had to find company facts in a synthetic local document store, including two later corrections to revenue figures. On the second batch of tests, GLM-5.3 completed two of its three runs. In the other, it kept searching for correction notices that did not exist until it hit the 60-step limit. DeepInfra reports that failed run cost $0.065. The median research run cost about $0.020, at a promotional rate in effect on the test date.

A median hides the cost of the third run. It also says nothing by itself about what happens after failure: whether a person intervenes, the job is abandoned, or another attempt succeeds. None of those follow-up costs were measured in this test.

## The price of a cap

The step limit did something useful: it bounded the search. Without a cap, an agent stuck looking for a nonexistent correction can continue consuming tokens. But a low cap can also stop a task that would have succeeded with more room.

DeepInfra describes an earlier batch with a 40-step limit and tighter output limits. In that batch, some coding runs for GLM-5.3 and Kimi K3 exhausted their output budgets on reasoning before making a tool call. The company raised the limits for all three models and reran the tests; all three coding runs passed for each model in the second batch. Because both step and output limits changed, those results cannot isolate the effect of either setting alone.

A buyer has two choices to price. Giving an agent more room can increase the cost of a failed run. Cutting it short can increase the number of tasks that need another route. The right ceiling depends on the cost of failure, not a model's advertised token price alone.

## A budget per accepted answer

For planning, divide the total cost of all attempts by the number of answers accepted under the same test. Include failed runs in the numerator. Add any human review, external search charges and retries when those costs are actually incurred. Record the fraction of jobs escalated or abandoned alongside the average: an apparently cheap system can simply leave more work unfinished.

An illustrative calculation makes the accounting clear. If three attempts cost $0.02, $0.02 and $0.065, and two answers are accepted, the model bill is $0.105 divided by two, or 5.25 cents per accepted answer. The two successful-run prices here are hypothetical; DeepInfra published a median and the failed-run cost, not all three individual costs in its summary. This calculation is not an observed result from its experiment.

The company also reported that 75% to 94% of research input tokens were served from cache, depending on the model. Those discounts helped shape the bill. Its comparison with other providers applied published prices to token counts measured on DeepInfra, rather than rerunning the agents elsewhere. Different cache hits or model behavior could change a customer's result.

Three runs on one synthetic research task cannot establish a general failure rate or a winner. They are enough to suggest what to log in a pilot: every attempt's cost, whether the output passed a meaningful check, and what happened when the budget ran out. Keep the failed $0.065 run in the cost total, even when it produces no answer.
