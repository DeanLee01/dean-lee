---
title: "What agent memory saves, and what it costs"
description: "A long-horizon benchmark finds that persistent memory can save exploration tokens while carrying costly mistakes across tasks. Buyers need both sides of the ledger."
pubDate: 2026-12-09
---

An agent that remembers the shape of an API should spend less time rediscovering it. That is a sensible reason to pay for persistent memory. If the same agent remembers an exception as a general rule, though, the saving can be spent repeatedly doing the wrong thing.

[DejaVuBench](https://arxiv.org/abs/2612.10884), a study by Dongyang Fan and colleagues, tests this tradeoff across six long-horizon task suites. The authors compare fresh sessions with retained context, agent-written files and an external memory system. Their conclusion is narrower than either a sales pitch or a dismissal: memory often cuts repeated exploration, but the systems tested do not consistently improve task success.

The distinction changes how a buyer should compare an agent with memory to one without it. Tokens per task are useful, but a cheaper failed task can still be expensive once someone has to discover and correct the error.

## A cheaper run with a worse answer

One of the study's task suites, APIArch, simulates financial operations at a fictional company. In the authors' reported results for Claude Sonnet 5.5, independent sessions passed 57.9% of tasks, using an average of 408,300 input and 11,100 output tokens per recorded task. With agent-managed file memory, the corresponding figures were 31.8%, 149,800 and 3,300. Those pass rates are means across seeds; the file-memory result had a 39.8 percentage-point sample standard deviation.

That is a striking combination: much less reported token use and a lower average success rate, with substantial variation between runs. It is also one model, one simulated suite and a small number of seeds, not a forecast of what a particular team's agent will do. Other configurations in the same table improved on the independent-session control. For GPT-6.1-Sol on the same suite, the tested external memory system averaged 79.4% against 72.2% for independent sessions, though its reported input and output token use was slightly higher.

The cost comparison has another limitation. The paper says its plotted Mem0 token usage excludes the memory extractor model. Token counts also are not dollar bills: input and output may be priced differently, and storage, retrieval and human review can cost money. A buyer comparing configurations needs the full invoice and the work needed to resolve failures.

## When the old rule survives a policy change

The researchers designed PolicyDesk, a simulated support operation, with rules that change during the task stream. In one refund example, the applicable rule changes and later changes back. Some file-memory runs kept an outdated rule and failed tasks during the intervening period. Another stored a more adaptable procedure and performed differently.

This makes memory a path-dependent asset. A useful early observation can reduce discovery costs over many tasks; a wrong or expired observation can also be reused many times. The paper found this risk in carried context as well as external memory, so switching storage backends alone is not proof of a fix.

The incentive for a vendor is straightforward: lower token consumption is easy to show on a dashboard. The customer pays for outcomes, including the ones that require a human to unwind an incorrect action. A contract or evaluation that rewards only token reduction can make the two parties disagree about what counts as a saving.

## Price the verification work

For a team evaluating persistent memory, the useful comparison is a matched set of recurring tasks with and without it. Count completed, verified outcomes alongside tokens and review time. Include at least one changed policy or permission and inspect whether old notes remain in use. Run the comparison more than once: the study's seed variation is part of the result, not noise a buyer can safely ignore.

Verification has a cost too. A person checking every remembered rule on every task may erase the saving. A more selective policy can attach a source and scope to rules, then recheck those whose failure would be expensive or whose underlying policy changes. Those are purchasing and workflow choices, not claims that the paper proved a particular control works.

The same caution applies to retries. In the study's coding-task experiments, retaining notes from failed attempts did not consistently beat independent attempts. Detailed verifier feedback improved results in the tested SWE-Marathon setting, but obtaining feedback is itself work. The attractive price is the cost per verified outcome after memory, feedback and review are included, not the smallest token count on a successful-looking run.
