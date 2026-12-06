---
title: "The cost of a cryptography deadline"
description: "Two AI labs are accelerating their cryptography migration. Their announcement leaves customers with an earlier planning problem and an unusually large information gap."
pubDate: 2026-12-07
---

Anthropic and OpenAI have moved a multi-year infrastructure plan into the first half of 2027. In a [joint statement on December 5](https://www.anthropic.com/news/joint-statement-cryptography), the companies said researchers testing unreleased models separately found weaknesses in some cryptography used on the internet. Both now plan to accelerate their own migration to post-quantum cryptography, with critical systems finishing earlier.

The companies say the findings do not affect NIST's post-quantum standards and do not pose an immediate threat to the public. They also say they have withheld their methods and exact discovery timelines. Those limits matter: the statement does not identify the affected algorithms or give customers enough detail to calculate the chance of a compromise. It does not establish that internet encryption has broadly failed.

There is a good reason to restrict a finding that could help an attacker. The labs say they reported the weaknesses to the US government and consulted on disclosure. Giving defenders time to prepare can be worth more than publishing a complete technical account immediately. The cost is that everyone outside that circle must make spending decisions with less information than the people who found the problem.

## A deadline is not a budget

A lab that can bring a migration forward by years has choices a smaller customer may not. It can assign engineers, negotiate with suppliers and test changes across its own infrastructure. Those resources have a price even if no one publishes the invoice: work displaced from other projects, additional testing and the risk of disrupting systems that need to keep talking to one another.

For a bank, a software vendor or a hospital, the bill may arrive in pieces. A supplier may need an upgrade before a customer can replace a dependency. A customer may have to test whether a new version still works with an older partner. A device that cannot be updated cheaply may need a different treatment from a service under direct control. These are possibilities, not costs measured by the labs' announcement.

The lab's 2027 target is evidence of its own planned response, not a universal deadline for every organization. It gives other buyers a reason to ask suppliers for a migration schedule and evidence of compatibility. It does not tell them which individual system to change first.

## What a customer can decide now

NIST's [migration FAQ](https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/FAQ/) describes cryptographic discovery and inventory as a basis for risk-based migration decisions. It also addresses interoperability and benchmarking. That is useful guidance even though the FAQ's migration program is framed around the threat of future quantum computers; the labs' statement describes separate weaknesses and does not say a quantum computer caused them.

Start by identifying where an organization relies on cryptography, who owns each component and whether its supplier can change it. Then rank systems by the consequences of a failure, the time data must remain confidential and the difficulty of replacing the component. Test proposed changes with the systems on the other side of the connection before treating a vendor's availability date as a completed migration.

This is a portfolio decision under uncertainty. Suppose two systems face an unknown probability of a cryptographic problem. If one protects records that need confidentiality for decades while the other carries short-lived public data, the first may justify earlier investigation even before the technical details are disclosed. That is a prioritization example, not an estimate of either system's exposure to the reported findings.

## Who holds the information

The labs have more information about their own findings than their customers do. That gives their migration schedule informational value, but it does not turn their private knowledge into a public proof. Customers can ask for dated supplier commitments, supported algorithms, dependency inventories and test results without assuming every supplier has access to the undisclosed research.

The labs also have an interest in the way this story is understood: they are both sources of the discovery and providers of products affected by trust in AI. That is not evidence that their warning is wrong. It is a reason to separate the companies' reported observations from independent assessment when enough information becomes available.

The near-term distribution has several outcomes. A narrow weakness with a manageable replacement path would make the accelerated spending look like insurance. A wider or harder-to-replace dependency could make the same preparation look late. The statement gives no basis for assigning probabilities to either. The defensible purchase today is visibility into dependencies, followed by migration work that can be tested, rather than a wholesale promise that every system can be converted on the labs' timetable.
