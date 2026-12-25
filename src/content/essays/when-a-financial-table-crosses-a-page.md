---
title: "When a Financial Table Crosses a Page"
description: "A financial OCR benchmark separates page recognition from document continuity. A parser test should do the same."
pubDate: 2026-12-26
column: "The AI Invoice"
---

A PDF parser can extract every page of a financial report and still leave a developer with a broken table. A heading may sit at the bottom of one page while its rows continue on the next. If the extraction treats them as unrelated tables, an application may retrieve a number without the label that gives it meaning.

A December preprint from Wen Bo and colleagues at Alibaba Cloud's Qwen DianJin team and the University of Electronic Science and Technology of China gives developers a way to think about that failure. [Dianjin-DocBench](https://arxiv.org/html/2612.08145) evaluates 712 documents and 1,033 pages across 16 financial and finance-related categories, in Chinese and English. The authors annotate page contents and the links needed to reconstruct material split within or across pages.

The distinction changes what a buyer should test. A page-level transcription score can say whether a parser recognized a row. It cannot on its own establish whether the row was attached to the right table elsewhere in the document.

## Recognition and joining are separate jobs

The authors score text, formulas, tables and images at page level. They also evaluate the reconstruction of split text and tables separately. Their overall page score excludes reading order and truncated-content reconstruction. A high overall score therefore should not be read as a score for connecting every continuation.

For cross-page tables, the paper reports a link-recovery F1 of 74.24 for MinerU2.5-Pro and 83.64 for Kimi K3 under its tested configurations. F1 combines precision and recall; it is not the percentage of financial statements that can be used without review. Those results apply to the benchmark's annotated continuations, not to every parser version or document collection.

The same models face a different problem when a table is fragmented on one page. In the study's same-page table joining test, the researchers evaluated general vision-language models because the specialized OCR systems they tested did not support that task. Kimi K3's link F1 was 12.92. The cross-page and same-page figures cover different tasks and examples, so the gap does not measure a controlled change in page layout. It does show why a single page score is too coarse a purchasing criterion.

## Build a test around the answer

Start with a small set of documents that resembles the production workload. Include tables spanning pages, repeated headers, footnotes and pages where a table shares space with other material. Keep the source pages and the expected row, column, period and unit for each answer. A readable Markdown file is useful, but the acceptance test should check those relationships against the source.

For a retrieval application, ask questions whose answers depend on both sides of a page break. Record whether the retrieved passage includes the heading and the relevant row, then check the final answer against the original document. A missed continuation and a wrong number are different failures, even if both lead to an answer a reviewer must correct. Add ordinary single-page tables to the sample as well; a workflow should not pay the same review cost for every page without evidence that it needs to.

The economic comparison should include the people checking exceptions. Suppose a team processes 1,000 documents and spends five minutes inspecting each one: that is about 83 hours of review. If a validation step identifies a smaller queue without missing consequential errors, the review bill can fall. The 1,000 documents and five minutes are hypothetical, and the benchmark does not establish the savings or validate any particular queueing method. A team needs to measure missed errors before relying on selective review.

## Choosing where to parse

A local extraction library can be a sensible baseline for selectable-text PDFs, especially where documents cannot leave the environment. Test it on the same continuation cases before adding a paid service. For teams that need a hosted PDF-to-Markdown option, [KolmoPDF](https://kolmopdf.com) advertises extraction of tables and formulas and API access. Its website lists parsing at two credits per page. The benchmark did not evaluate KolmoPDF, so its results cannot be used to claim that the service joins these tables correctly.

For any hosted parser, check the data-handling terms against the documents you intend to send. Then compare the extraction output, failed continuations and human review time on your own sample. A page price can make the first estimate easy; the expense of finding and repairing a lost table header belongs in the same estimate.
