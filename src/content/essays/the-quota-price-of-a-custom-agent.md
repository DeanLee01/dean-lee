---
title: "The Quota Price of a Custom Agent"
description: "A short-lived Antigravity quota change shows why subscription buyers need to know how their allowance is metered."
pubDate: 2026-12-06
---

A subscription can have a stable monthly price and a moving price per task. When a provider changes how quickly a feature consumes an allowance, the customer can afford fewer runs without seeing a larger invoice.

In late November, users of Google's Antigravity CLI [reported that custom agents were consuming quota at roughly four times the default rate](https://github.com/google-antigravity/antigravity-cli/issues/1890). A maintainer confirmed that custom-agent conversations drew quota at a higher rate, and said the default and built-in agents were unchanged. On November 30, the maintainer said the change had been made to combat abuse and had been reverted server-side. No client update was required.

Abuse prevention is a legitimate reason to change a subscription's economics. A flat subscription gives the provider an uncertain cost per customer, and a small number of unusually expensive uses can make a generous allowance difficult to sustain. The provider also has information about aggregate usage that individual subscribers cannot see. That still leaves the customer with a planning problem when the metering rule changes during the billing period.

## Four times the quota is not four times the invoice

The issue's original report compared quota consumption for custom-agent and default-agent requests. The fourfold figure is a user-reported observation, not a published rate that can safely be applied to every plan or workload. Another commenter reported a small test on an Enterprise Plus project that did not show a fourfold difference per token. The tests used different environments, and neither establishes a universal rate.

Suppose a task normally consumes one unit of a fixed allowance. If the same task consumes four units under a particular configuration, a user with a 100-unit allowance can run at most 25 such tasks instead of 100, assuming everything else stays equal. That is a 75% reduction in capacity, not an automatic quadrupling of a cash charge. A team may respond by buying more capacity, changing its workflow, or waiting for the allowance to reset. Each has a different cost.

The maintainer's explanation established that the higher custom-agent rate was intentional at the time; it did not establish that every user's fourfold measurement was correct. The subsequent reversal also means an instruction to avoid custom agents solely because of that specific change would already be stale.

## Who carries the uncertainty

For a subscriber, the useful unit is accepted work per reset period. A plan's headline price says little about that number unless the user can see how requests draw down the allowance. A change to the meter transfers some uncertainty from the provider's compute budget to the customer's schedule.

A provider has discretion to protect its service, and customers have discretion to choose another configuration or contract. Neither decision requires assuming bad intent. But customers need enough notice and usage detail to compare the options. If a project depends on a feature, the cost of discovering a changed rule halfway through a week can be a missed deadline rather than a line on a bill.

For a team evaluating a subscription, record allowance consumption and completed tasks over comparable work before relying on a capacity estimate. Keep plan, model, agent configuration and reset window alongside the result. A small sample can reveal a reason to investigate; it cannot prove that a rate applies across accounts or that the provider's meter will remain unchanged.

The Antigravity incident ended with a reversal. Its durable lesson for a buyer is to budget for the work the allowance actually covers and to treat undocumented metering as a source of capacity risk.
