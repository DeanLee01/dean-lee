---
title: "The Cost of an AI Emergency Stop"
description: "California is preparing AI shutdown guidance. The economic value of a stop depends on what happens to customers when a model is switched off."
pubDate: 2026-12-13
column: "The AI Invoice"
---

A company buying access to an AI model is buying availability as well as intelligence. If a provider has to suspend a model during a safety emergency, a customer may lose a service on which other work depends. That interruption can be worth accepting if it prevents a larger harm. It still has a cost, and the contract decides who absorbs much of it.

On December 11, California Governor Gavin Newsom [directed state agencies to prepare for proposed AI safeguards](https://www.gov.ca.gov/2026/12/11/governor-newsom-issues-executive-order-advancing-an-emergency-shutoff-caps-on-rsi-and-stronger-encryption-to-inform-pending-legislation/). The governor's office says the work includes guidance for risk containment and emergency model shutdowns, as well as defining measures related to recursive self-improvement. Legislators are considering changes to state law. The announcement describes preparation for potential new authority; it does not say those proposed shutdown powers have already been enacted.

The safety case is straightforward. A dangerous system can cause harm while its operator and public authorities debate what to do. A tested way to contain it could reduce the time between recognizing an emergency and stopping the relevant activity. A shutdown procedure also gives customers a reason to ask what a provider can actually isolate, instead of relying on a promise that someone will know what to do.

## One model, many dependencies

The practical cost depends on the scope of the interruption. Suspending one risky capability could leave other services running. Taking an entire model offline could interrupt unrelated customers too. Neither outcome is guaranteed by a policy headline: the feasibility of a narrower stop depends on the provider's technical setup and the incident.

Consider a hypothetical application that processes 1,000 documents a day. If a model is unavailable for four hours and arrivals are evenly distributed, roughly 167 documents accumulate. That is a backlog, not necessarily 167 lost jobs: some may be processed later, and actual arrivals may be uneven. If each delayed document needs ten minutes of paid manual handling, however, clearing all 167 manually would take about 28 staff hours. The example assumes no spare capacity, no successful fallback and no automation during the outage. Those assumptions are the point of the calculation, not a forecast of California's policy costs.

A second provider can reduce dependence on a single service, but it comes with its own expenses. A team may have to adapt prompts, compare outputs and examine how each provider handles sensitive documents. Paying for an alternative without checking whether it can do the same work under time pressure is a form of insurance with an unknown payout. For some low-stakes tasks, waiting for the original service may be cheaper than maintaining that alternative.

## Bargaining over the interruption

A large customer can ask for notice procedures, incident communications and a tested migration plan. A smaller customer may have to accept standard terms. An availability guarantee is useful to read alongside its exclusions and remedy: a service credit is not necessarily enough to cover missed deadlines or a queue of manual work. I would treat those terms as a pricing issue alongside the per-token rate.

Providers face a different tradeoff. A containment plan that is easy to trigger can limit harm quickly, but a broad stop imposes costs on users who did nothing wrong. A narrow plan can protect more customers, provided the dangerous activity can actually be separated. The state also needs people with enough technical knowledge to assess those claims. Newsom's announcement includes changes to state hiring classifications and pay scales intended to build that expertise.

The governor's office describes emergency shutdown authority and limits on recursive self-improvement as recommendations informing legislation. The eventual rules, if enacted, will determine who can order a stop and under what circumstances. Until then, buyers can still ask their providers a concrete question: what can be stopped separately, and what happens to existing work when it is? The answer will tell them more about the likely cost of an interruption than a general promise of safety.
