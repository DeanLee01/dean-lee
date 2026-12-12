---
title: "The Price of a Wrong PDF Table"
description: "A cheaper PDF extraction pipeline can become expensive when a misplaced column changes the answer an AI system retrieves."
pubDate: 2026-12-12
column: "The AI Invoice"
---

A developer building a question-answering system for technical reports can make an early saving by extracting plain text from every PDF. The expensive part may arrive later, when a table has lost its column boundaries and the system answers confidently from the wrong number.

There is a sensible case for starting with ordinary text extraction. Many PDFs contain selectable text, and a local library lets a team inspect the result without sending the document to a cloud service. For straightforward pages, adding a paid parser before measuring the baseline can buy work that was already good enough.

The baseline needs a test that reflects what the application will ask. A successful extraction job, a nonempty string, or a page count says little about whether the number next to a year in a financial table still belongs to that year.

## What the PDF actually contains

[PyMuPDF's text extraction documentation](https://pymupdf.readthedocs.io/en/latest/recipes-text.html) explains that text in a PDF may not be stored in the order a reader sees. A header inserted after the rest of the page, for example, can appear at the end of the extracted text. Its `sort` option orders output by position and can improve reading order, but a team should inspect the result on its own layouts.

Tables have a separate problem. PyMuPDF notes that a visually apparent table is often ordinary text positioned on a page, rather than an embedded spreadsheet. Its `Page.find_tables()` method detects tables and provides an interface to pandas. This gives a developer a local baseline for table extraction, with results that still depend on the source page.

Scanned pages introduce another cost. [PyMuPDF's page documentation](https://pymupdf.readthedocs.io/en/latest/classes/page/text.html) describes `get_textpage_ocr()`, which uses Tesseract for OCR. The documentation warns that, in partial OCR, recognized text follows the existing legible text and therefore is not necessarily in reading order. A system that mixes a digital paragraph with a scanned chart label should check both the characters and their placement.

## Pay for the pages that need the work

Consider a 100-page report with 90 pages of ordinary selectable prose and 10 pages containing tables or scanned material. Those figures are an illustration, not a measured workload. Extracting all 100 pages with a local tool may be adequate; parsing all 100 through a paid service may be simpler to operate. A third option is to identify and send only the 10 difficult pages, provided the application can keep their page references and reassemble the results correctly.

[KolmoPDF](https://kolmopdf.com) describes PDF-to-Markdown parsing for technical documents and lists a rate of two credits per page. On that rate, the hypothetical 10-page subset costs 20 credits for one parsing pass; all 100 pages cost 200 credits. These are credit counts, not dollar quotes. They exclude retries, the cost of identifying pages, downstream model calls and human review. Cloud processing also requires checking whether the document may be sent to an external provider; the service's enterprise deployment option is a separate arrangement.

Markdown is an output format, not an accuracy guarantee. A parser that produces an attractive table can still assign a value to the wrong column or omit a footnote. Before choosing it for a corpus, compare a sample of the actual documents against their rendered pages. Include at least one multi-column page, a dense table and a scan if those occur in the workload. Record page numbers and check column headers, units, negative signs and footnotes alongside the extracted values.

The economic comparison is the full cost of an accepted answer: extraction, model calls and the time spent finding and correcting errors. If local extraction passes the checks, keep it. If a small group of layouts accounts for most failures, paying to parse that group can be cheaper than processing every page. The size of that advantage is a property of the documents and the review process, not a number a vendor can establish from a price list.
