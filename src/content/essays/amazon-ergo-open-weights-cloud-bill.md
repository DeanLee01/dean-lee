---
title: "Amazon's open weights still have a cloud bill"
description: "Ergo gives customers another way to run a model, while Amazon competes to sell the compute behind it."
pubDate: 2026-12-06
---

Amazon's [Ergo announcement](https://www.aboutamazon.com/amazon-ergo) gives a customer a choice that a closed API cannot: download the model weights and run them elsewhere. That option has value even for a customer who stays on Amazon Bedrock. It changes the outside alternative in a negotiation over price, capacity and data handling.

On December 1, Amazon said Ergo would be available as open weights and through Bedrock. For the Bedrock version, Amazon advertised $1 per million input tokens, $0.03 per million cached input tokens and $3 per million output tokens. It also claimed more than 400 output tokens per second on its Trainium3 infrastructure. Those are Amazon's published prices and speed claim, not an independent measurement of what a particular application will pay or achieve.

The attraction is straightforward. A fast hosted model can reduce the time a person waits for an answer. A downloadable model can give an organization more control over where it runs and how it is customized. Both can be useful. Neither choice makes the cost of running the application disappear.

## The cost of an outside option

Consider a hypothetical workload with ten million uncached input tokens and two million output tokens. At the advertised rates, the token charges would be $16. With the same output and ten million cached input tokens, they would be $6.30, assuming all those input tokens qualify for the quoted cached rate. These are arithmetic examples, not estimates of a production bill. They exclude other charges and any repeated work needed to get an acceptable result.

Self-hosting moves the decision from token pricing to capacity. The buyer must pay for hardware or rented accelerators and the people who keep the service available. An intermittently used machine can be expensive per completed task even when its owner pays no model licensing fee. A busy installation with predictable demand may make the opposite trade attractive. The relevant comparison is cost per accepted task, including failed attempts and human review, rather than the lowest visible token price.

The weights do not remove all contractual limits either. Amazon describes its [Ergo license](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md) as free of charge and says commercial use and redistribution are permitted subject to its acceptable-use policy. Buyers should read the actual terms before treating portability as unrestricted.

## Amazon sells both choices

Amazon has an incentive to make the downloadable model useful and to make Bedrock convenient. If customers host Ergo on their own equipment or with another provider, they gain an alternative to Amazon's API. If they host it on AWS, Amazon can still sell the underlying infrastructure. The announcement says Ergo runs on Trainium3 on Bedrock and can also be hosted on SageMaker AI; it also says customers can run the weights on their own hardware.

That arrangement need not be a trick. A provider can earn revenue from compute while customers genuinely gain bargaining power. But portability is a gradient, not a switch. Moving the weights is only one part of moving a service. A buyer also has to account for serving software, integrations, performance testing and operational responsibility. The greater those costs, the less pressure a nominal alternative puts on the incumbent's price.

Amazon's faster Turbo mode illustrates why the model and the infrastructure should be priced separately. The company says the mode uses Trainium3SR alongside Trainium3, is in limited preview and has pricing still to be announced. The announced speed is a vendor claim for that configuration; it is not a price quote or a guarantee for a customer's workload.

For a buyer, the useful next number is the cost of completing the same set of tasks to an agreed standard on each viable deployment. Include the cost of an idle server and a reviewer correcting the answer. Open weights make that comparison possible; they do not settle it in advance.
