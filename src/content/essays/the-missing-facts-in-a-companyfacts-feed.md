---
title: "The Missing Facts in a Companyfacts Feed"
description: "The SEC's free XBRL API is a useful starting point for a financial research pipeline, but company-specific tags and segment data need another route."
pubDate: 2026-12-29
column: "The AI Invoice"
---

A developer building a company research assistant can get a long way with the SEC's free companyfacts API. It returns a company's standardized XBRL concepts in one JSON response, with no API key. For a question about consolidated financial statements, that is a much cheaper starting point than asking a model to read every filing from scratch.

The shortcut has a boundary. The SEC says its XBRL APIs aggregate facts that use a non-custom taxonomy and apply to the entire filing entity. A company can also create its own taxonomy extensions. A pipeline that treats companyfacts as a complete inventory of the filing can therefore turn an absent entry into a false answer: "the company did not disclose this."

The [SEC's API documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) describes both the filter and the endpoints. It is a useful design specification for deciding where automation ends and a filing search begins.

## Start with the question

Suppose an assistant is asked to compare a company's consolidated accounts payable across years. The SEC's companyconcept endpoint can return facts for that concept, grouped by unit. Companyfacts puts the company's concepts together in one response. Either can reduce the amount of text an application needs to process.

The developer still needs to select the right filing, date and unit. A balance-sheet amount is measured at a point in time; revenue covers a period. A value found in a later filing may refer to an earlier period. Keep the filing reference beside the selected value so that a reviewer can trace the answer back to its source.

Now change the question: how much of a particular commitment relates to one customer or business segment? That is a request for a narrower disclosure. The SEC's entity-wide, standard-taxonomy filter does not promise to return every fact needed to answer it. A missing entry should trigger a search of the relevant filing and notes, not a zero in the output.

## What the free endpoint saves, and what it doesn't

The cost of a research answer has two parts: obtaining candidate facts and checking whether they support the question. Companyfacts can make the first part inexpensive. The second becomes more demanding when a question needs a custom concept, a segment breakdown or the wording around a commitment.

The SEC's frames API makes a different tradeoff. It selects a last-filed fact that most closely fits a requested calendar period. The SEC cautions that companies have different fiscal calendars and that start and end dates in a frame can differ. A cross-company comparison should retain those dates instead of presenting every row as an identical quarter.

For a small set of questions, a direct filing lookup may be enough. For a larger research workflow, a team must decide whether to maintain its own filing and notes search or use another disclosure research service. [Eqvero](https://eqvero.com) provides US and Hong Kong disclosure research, including source search and financial calculations through its API and MCP tools. Its disclosure library is still being expanded, according to its website. The appropriate comparison is the cost of coverage and review for the questions a team actually asks, not the number of documents an assistant can summarize.

## Make absence visible

A useful response can distinguish three states: a fact found in the selected source, a fact not found by the current search, and a question that needs manual review. These are different from a confirmed zero. For a missing companyfacts result, retain the concept, period and filing searched, then open the relevant disclosure before drawing a conclusion.

That policy makes the cheapest path available for standardized facts while reserving review time for the parts of a filing the endpoint was never intended to cover. The savings depend on how often a user's questions stay on the cheap path; no API description can supply that rate for a particular workload.
