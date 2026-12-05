---
title: "The public option in open models"
description: "OpenEuroLLM's Prelude 9B makes a training record available. Its economic value depends on who can afford to turn it into a service."
pubDate: 2026-12-06
---

A publicly funded model can give buyers a second option without becoming their first choice. The option has value when it makes a supplier negotiate, or when a research team can inspect an alternative it would otherwise have to recreate. But someone still has to pay to make that alternative usable.

[OpenEuroLLM's Prelude 9B announcement](https://openeurollm.eu/blog/prelude-announcement) gives the argument a concrete form. The consortium, co-funded by the European Union, says it trained the text-only base model on the Leonardo supercomputer using 1,024 GPUs and approximately 10 trillion tokens. It has released weights, checkpoints, configuration, code, training logs and evaluation results under Apache 2.0. The training-data collection for the pre-annealing phase is available; the consortium says it is still packing data for the annealing phase.

That record is more useful for scrutiny than a set of weights alone. A researcher can inspect the training recipe and compare intermediate checkpoints; a downstream developer has more material to investigate how the model was produced. The announcement describes data spanning 35 languages, while saying 80% of the top-level mix is English, math and code. A European project can widen the set of languages it considers without making every language equally represented or equally accurate.

## The missing service

There is a reasonable case for spending public money here. Training runs have large upfront costs, and a shared artifact can be reused by people who did not finance the original run. An open recipe can also lower the cost of checking a model's provenance or adapting it for a particular language. Those benefits are difficult for a single buyer to capture, so a purely private investment calculation may leave some of them unfunded.

The expense does not stop with the training run. Prelude is a base model, not an instruction-tuned assistant. The consortium says it lacks conversational ability and refusal behavior and should not be deployed as a chatbot without further fine-tuning and safety mitigations. Anyone building a service must decide who pays for that work, for hosting and for evaluation on the tasks customers actually need. The announcement says an instruction-tuned version is planned, but a planned release is not a current service.

A commercial API can bundle those costs into a price per use. An open model lets a buyer change suppliers or operate a version itself, but the practical alternative depends on the cost and quality of that operation. For a small team with intermittent demand, paying a provider can still be the cheaper choice. For an organization with specialized language requirements or a reason to inspect the training process, paying for adaptation may be worthwhile even when the invoice is higher.

## Who gets bargaining power

The release gives potential adopters an asset they can examine and modify. It does not give them free access to the machines and staff needed to run it. A cloud provider or specialist integrator can turn the open model into a managed product and charge for that convenience. If few suppliers offer dependable hosting and support, some of the negotiating power shifts from the model's creator to those suppliers.

That is still a different market from one in which a single provider controls both model access and the only practical way to use it. The strength of the outside option depends on whether another supplier can take over at an acceptable cost and quality. The consortium's reported benchmark results are relevant to that calculation, but they are its own evaluation of selected tests, not a price quote or proof that a particular customer's workload will work.

The public return should be judged over a distribution of uses, not by whether Prelude wins a chatbot comparison today. A research group may value the checkpoints; an institution may value a model it can adapt; a small application may find a hosted API more economical. The cost of the original run is shared through public co-funding, while the later costs fall on whoever turns the release into a working service. How much competition that creates will depend on what those later bills buy.
