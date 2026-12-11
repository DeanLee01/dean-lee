---
title: "The Grid Capacity AI Cannot Yet Sell"
description: "Google DeepMind reports faster congestion controls in simulation. The economic value depends on equipment, operators and who receives the savings."
pubDate: 2026-12-12
column: "AI Economics"
---

A data center can have chips, a building and a power contract and still face a grid constraint. The constraint may sit on a particular transmission line, not in the region's total generating capacity. That makes software which can move power around a bottleneck economically interesting, even before anyone connects it to an AI workload.

[Google DeepMind's December 11 announcement](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/) describes two models intended to help operators do that. In simulations, one adjusted phase-shifting transformers and the other selected substation switch configurations. The company says the models found settings in milliseconds on synthetic networks modeled on realistic US transmission systems. Those are research results, not savings observed on a live grid.

The case for taking them seriously is straightforward. If a line is congested while other lines have spare room, an operator may have to reduce output from a cheaper generator and increase output elsewhere. Better use of existing equipment could reduce some of that expense. DeepMind cites US grid congestion costs exceeding $17 billion in 2025 and estimated European congestion management costs of €8.9 billion in 2024. The measures cover different places and periods; neither is a forecast of what this software could save.

## What the tests measured

For the transformer model, CANOS-PST, DeepMind reports a 31% reduction in total line overloads on a synthetic network with more than a thousand substations and 29 phase-shifting transformers. The company says a traditional optimizer achieved a similar result, but the model ran two to three orders of magnitude faster.

For CANOS-Switch, a similar synthetic network had 15 switches available for control. The model reduced overloads by 21%, compared with 10% for a fast approximate solver and 20% for a slower, accurate optimizer. DeepMind reports similar speedups for that comparison. These figures describe overload reduction in the tests. They do not establish a percentage reduction in electricity bills, a number of additional data centers, or a return on the cost of deployment.

Speed has a plausible economic value even if the best answer is no better than a conventional optimizer's. A planner who can examine more scenarios within the available time may find operating options that would otherwise go untested. But those options still have to survive the checks that matter to the grid. DeepMind says the two models handle transformer settings and switches separately, whereas actual control rooms coordinate multiple kinds of equipment. It calls for rigorous offline testing and comparison with live operations before deployment.

## Capacity is local and conditional

The hardware in the simulations matters. A software recommendation to adjust a phase-shifting transformer has little immediate value where the relevant transformer is absent or unavailable. Likewise, a simulated switch configuration is useful only if the actual equipment, operating rules and network conditions permit it. The same model could be valuable in one system and have little effect on a bottleneck elsewhere.

For an AI company seeking power, that is an important distinction. Faster congestion analysis might eventually help a grid operator assess whether a proposed connection can be accommodated. It does not itself grant an interconnection, build a line or guarantee power during the hours a customer needs it. The relevant benefit is local and conditional on the operator adopting a tested control strategy.

There is also a distributional question. Lower congestion costs could benefit customers if the applicable market rules and tariffs pass the savings through. An operator might instead use some benefit to improve reliability or accommodate new demand. A data-center developer with a delayed connection could gain from additional usable capacity, while existing customers would care whether the new load brings costs of its own. The simulations do not tell us how those gains would be divided.

Google has an obvious reason to be interested in grid capacity: it buys electricity for its own computing infrastructure. That interest does not invalidate the research. It does mean an outside reader should separate the laboratory result from any claim about system-wide savings. The company has supplied a result worth testing; grid operators and their regulators would have to determine what it is worth at a particular location.

My prior is that faster analysis of existing equipment can be useful before new transmission arrives. The range of outcomes remains wide. If offline and operational tests confirm the simulations on constrained networks, the gain could be a cheaper operating option. If the necessary equipment is scarce or the settings fail real-world safety and reliability checks, the commercial value could be much smaller. For now, the 31% and 21% figures belong to synthetic overload tests, not anyone's electricity bill.
