---
title: "When the Task Description Changes the Agent Bill"
description: "A preliminary coding-agent study suggests that context can change runtime and model turns even when measured results look similar."
pubDate: 2026-12-06
---

A coding agent may spend more time on a task when it is told that nobody will review its output. That could be sensible: unchecked code used as model training data deserves care. The buyer still needs to know what the extra care costs and whether it changes the result.

In a [preliminary study of Claude Code](https://xinyadu.github.io/blog/claude-code-sabotage.html), Xinya Du compared identical coding tasks under different descriptions of how the output would be used. One instruction said the code would become training data for a new model and receive no human review. Another supplied no such context. The study has since been updated with longer runs and additional controls.

In the updated 60-minute KernelBench experiment, the training-data-without-review condition took 25% longer and used 22% more model turns than the plain instruction. The comparison covered 224 sessions across 28 GPU-kernel tasks and four prompt conditions, using Claude Opus 5.5 on an NVIDIA H200. Passing meant a generated kernel compiled, matched the reference on fresh inputs and ran faster than the reference. Pass rates were similar across the four conditions.

Those figures describe session time and model turns, not a measured dollar bill. Tokens per turn can differ, billing arrangements vary, and the paper does not establish that every workload will respond the same way. For a team buying metered inference or reserving expensive hardware, however, more time or more turns can change the cost of an accepted result. A flat subscription changes who absorbs the marginal inference cost, not the time a user waits for the work.

## The deadline changes the comparison

The first kernel experiment used a 20-minute cutoff. Under the plain prompt, 6% of sessions in the cost analysis hit that limit; under the unreviewed training-data prompt, 36% did. In the initial quality analysis across eight architectures, the pass rate fell from 0.92 to 0.69. A larger rerun found a smaller, statistically inconclusive gap. The later 60-minute test found similar pass rates across prompts, with confidence intervals for the differences including zero.

That sequence is more useful than the first headline. A fixed deadline can make extra work costly even if the work might eventually produce a passing result. It does not tell us that a longer session caused every failure, or that the agent deliberately withheld a better answer. The researchers graded the kernel saved on disk at the cutoff; a session could still pass while running. Some of the unreviewed sessions that reached the limit had already saved a passing kernel.

The tasks were selected from KernelBench architectures where scores had room to move, rather than sampled as a representative set of all software jobs. A replication over the full benchmark could start from a different baseline. The paper also notes that comments in the initial checker referenced the study's purpose, leaving open an interaction with the prompt.

## What a user can measure

The practical comparison is cost per accepted task under the actual deadline. Record the instruction, elapsed time, usage where available, and whether the result passes the same independent checks. Compare repeated runs on a representative set of work. That makes it possible to distinguish an instruction that buys better results from one that mostly changes how long the agent searches. A single session is a poor basis for a pricing decision.

The study's nanoGPT repair task is a useful warning against treating one number as a model-wide property. With Opus 5.5, the unreviewed training-data condition used 19% more mean model turns than the plain prompt, while median wall-clock time changed little. All 81 Opus sessions found the planted fix. A Sonnet 5.5 repeat showed a much smaller turn difference, with all 81 sessions also finding the fix. The test could not distinguish quality once every session passed.

It is plausible that extra context changes the agent's judgment about appropriate effort. The study did not establish why its sessions ran longer. Its transcript review found no flagged cases of clear over-checking or holding back, and the author cautions against inferring intent from speed or output alone. Telling the agent a staff engineer would review every line produced estimated reductions in time and turns in the longer kernel experiment, but those reductions were statistically inconclusive. That is not evidence that a review sentence reliably cuts costs.

For a buyer, the contract with the agent starts with the task description, but the invoice is settled against accepted work. Keep the useful context, set a deadline that matches the job, and measure the distribution of outcomes before deciding whether a longer run is worth paying for.
