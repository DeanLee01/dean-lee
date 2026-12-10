---
title: "The Agent Harness Has a Bill of Its Own"
description: "A vendor's comparison of eight coding-agent harnesses shows why model price alone cannot establish the cost of useful work."
pubDate: 2026-12-11
column: "The AI Invoice"
---

Choosing a cheaper model can lower an agent bill. So can changing the software wrapped around the same model. For a team paying by usage, that second choice deserves a place in the comparison: the interface can change how much context gets sent, how often the model is called, and how much work a person must review.

[MiniMax's new report](https://arxiv.org/abs/2612.13801) provides a useful, vendor-authored test. The company ran one M4 model checkpoint through eight agent harnesses on a 230-task suite. Each harness used its native defaults. In the reported snapshot, Claude Code scored 58.18% and MiniMax Code 57.59%, while their raw candidate token totals per assigned task were 48.23 million and 20.68 million respectively. The vendor's own harness used about 57% fewer tokens on that comparison.

That is a substantial gap under a controlled model choice. It is also a comparison made by a participant with a product to promote. The suite includes software engineering, terminal work, web search and other tasks, not a random sample of every team's coding work. The reported scores are verifier scores, and the comparison is a single run. MiniMax reports a paired 95% bootstrap interval for the score difference against Claude Code of minus 3.65 to plus 2.46 percentage points. That interval includes meaningful differences in either direction; it does not establish that the two harnesses are equivalent.

## Tokens are not dollars

Most candidate tokens in the comparison were cache reads. The report says cache reads accounted for 96.4% of MiniMax Code's candidate tokens and 97.7% of Claude Code's. The authors also calculate a weighted measure that prices cached input at one-fifth of uncached input and output at four times uncached input. On those assumptions, the figures are 5.01 million versus 11.16 million weighted tokens per assigned task, a 55% difference.

That weighting is a scenario, not a universal invoice. A different provider's cache terms, output rates or subscription rules change the calculation. The paper's candidate totals also omit non-M4 auxiliary calls in some role-routed harnesses. A buyer needs the entire bill, including calls outside the main model, before comparing vendors.

There is another accounting wrinkle: the report excludes one still-running task from each of the MiniMax Code and pi scores, but divides token totals by all 230 assigned tasks. Execution failures receive zero. Those choices belong beside the numbers when someone uses them to decide which system is cheaper.

## Price the attempts, not the wins

Suppose two systems each run 100 tasks. The first costs $80 in total and produces 40 accepted results; the second costs $60 and produces 25. Their costs per accepted result are $2.00 and $2.40. The lower total bill belongs to the more expensive source of accepted work. These are hypothetical figures, and acceptance must be checked against the same standard in both cases.

That standard matters because a test passing is only as useful as the test itself. An agent may satisfy a benchmark verifier while leaving a reviewer with work the verifier cannot see. Conversely, a more expensive run may be worth the extra cost if it reduces costly rework. The report itself notes that verifier acceptance is a proxy for value, and its attention estimates convert simulated interactions into time rather than timing human participants. It does not establish a measured saving in developers' working hours.

A practical trial can hold the model and a representative set of tasks fixed while comparing harnesses. Record every attempt, the actual charges for input, cache and output, and the time needed to review or repair the result. Then compare accepted work and costs together. Keep failed attempts in the denominator: removing them makes a system that gives up cheaply look better than it is.

## Who captures the saving

A harness vendor has an incentive to make its interface economical with a popular model. A model provider can compete on price and capability while a separate interface changes the amount of usage required. For a customer paying per token, the saving accrues directly to the customer, subject to contract terms. Under a flat subscription, the same efficiency might instead appear as more work within a usage limit; the provider's own costs and the customer's quota are not interchangeable.

The claim worth carrying into a purchasing decision is narrower than a product ranking. MiniMax's experiment shows that the same model can produce similar observed scores with very different token use in its chosen suite. It leaves open whether the saving survives a different model, a different workload, a full invoice and a human review. Those are the numbers to ask for before moving a team's work.
