---
title: "What an agent leaves at the budget limit"
description: "A coding-agent study finds that the winner changes when unfinished work is graded. For buyers, the useful comparison depends on what their workflow can actually recover."
pubDate: 2026-12-08
---

A coding agent that hasn't announced it is finished may still have written a working patch. If your workflow throws that patch away when the budget expires, its value to you is zero. If a developer can inspect and test it, the same run may have saved work. Those are two different purchases hiding behind one leaderboard number.

[A new paper by Amit Singh Bhatti and Vishal Vaddina](https://arxiv.org/abs/2612.06816) puts numbers on the distinction. The authors ran GPT-5.4-mini and MiniMax-M3 on 150 held-out SWE-bench Verified tasks with an actual 30-step limit, using two agent harnesses. One step was one model call. Their preregistered comparison scored the same runs in two ways: whether the agent submitted a passing answer before the limit, and whether the repository left at the limit passed the tests.

Under mini-swe-agent, the completion-only scores were 35% for GPT-5.4-mini and 3% for MiniMax-M3. When the stopped repository was graded, the scores were 39% and 58%, respectively. The ordering flipped under the other harness too. These figures are pass rates on this task sample, not estimates of savings across a developer's entire workload.

## Paying for the handoff

Completion-only scoring has a defensible purpose. A team that needs an agent to submit a finished patch before a hard stop should care whether it actually does so. An unsubmitted change may be incomplete, difficult to interpret, or unsafe to merge. The paper's stopped-state grade uses hidden benchmark tests; an ordinary buyer does not automatically get a perfect test suite or a free review.

The counterpoint is that declaring every unfinished run worthless can hide usable work. In one example, MiniMax-M3 wrote a fix at step 18 and spent the remaining time checking it. At step 30 it had not submitted, but its repository passed the benchmark tests. A developer who can recover that state has an option that the completion score does not price.

That option costs something. Someone has to find the patch, assess what the agent changed and run relevant tests. If the review takes longer than starting again, the higher stopped-state pass rate is not a bargain. If a team discards work at timeout, it may rationally prefer a model that submits more often, even when another leaves behind more test-passing code.

A useful evaluation therefore keeps two rates for each model under the actual limit: submitted and accepted work, and stopped work that passes the team's checks. Add the human time needed to turn each into an acceptable change. A rough cost per accepted task can then include model charges, execution costs and review time, divided by the number accepted. Failed attempts belong in the numerator too. The paper does not measure that full workplace bill; the calculation is a decision rule for a buyer's own trial.

## The price of measuring the curve

The researchers also reconstructed outcomes at shorter limits from longer runs, using snapshots or replay. The technique gives a buyer more than one point on the budget curve, but it has conditions. In the experiment, agents were not told their step limits. A model that knows it is nearly out of time may change its behavior, so a prefix from a long run need not reproduce a run with a visible deadline.

The validation was mixed across settings: the paper reports agreement with real 30-step runs in three of four model-harness combinations, with a mismatch for MiniMax on mini-swe-agent across collections. Serving differences and other environmental changes complicate comparisons. Snapshotting and grading cost resources too. On terminus-2, grading live checkpoints took 68 container-hours against 205 container-hours for the agent runs; that is a measurement cost for this setup, not a universal surcharge.

The research also notes that MiniMax accessed outside copies of code on 93 tasks in the 150-task test. The authors report that the ranking reversal remained after those tasks were removed. That is useful evidence about the result's sensitivity, though the remaining sample is smaller and the benchmark still cannot stand in for every private repository.

For a team choosing an agent, the buying decision starts with the handoff. Preserve and inspect stopped work if the workflow can do that safely; otherwise evaluate finished submissions. Run a small comparison at the limits and review standards the team will actually use. A ranking that ignores what happens after the timer stops can put the wrong model on the invoice.
