---
title: "Why a 429 Can Last Until Next Month"
description: "Anthropic uses HTTP 429 for both temporary rate limits and a monthly tier spend cap. A queue needs to distinguish them."
pubDate: 2027-01-02
column: "The AI Invoice"
---

A worker gets HTTP 429 from an API and schedules a retry. That is sensible for a temporary rate limit. On Anthropic's Messages API, the same status can also mean the organization has reached its monthly tier spend cap. Repeating the request cannot restore access while that cap is in force.

[Anthropic's rate-limit documentation](https://docs.anthropic.com/en/api/rate-limits) says a tier spend-cap response uses `rate_limit_error`, with `error.details.error_code` set to `enforced_spend_limit_reached`. It has no `retry-after` header. Access resumes at 00:00 UTC on the first day of the next month unless a higher limit is granted sooner.

That difference changes what a queue should do. A temporary limit calls for a delayed retry. A confirmed spend-cap response calls for pausing affected work and notifying someone who can review the limit. Neither rule requires treating every 429 without a header as a spend cap: Anthropic says not every 429 includes `retry-after`, so inspect the error code and message.

## A burst can hit a different limit

The Messages API has separate limits for requests, input tokens and output tokens per minute. Anthropic says capacity refills continuously under a token-bucket model; a nominal 60 requests per minute may be enforced as one request per second. Sending 60 requests at once can therefore fail even if the minute's total appears acceptable.

There is also a ramp limit on how fast usage for a model can rise. The documentation says a sharp increase can return a 429 even below the ordinary input and output token limits. For the Messages API, its error code is `ramp_limit_exceeded`. Anthropic recommends waiting at least the `retry-after` duration, holding traffic at a successful level, then increasing by at most one step per minute. The Message Batches API has separate limits and is not subject to those ramp limits.

Suppose a scheduled job has 600 requests and sends all of them at the top of the hour. Spreading them over ten minutes gives an average of one per second, but that alone does not guarantee success: the account's actual request, token and ramp limits still apply. The useful measurement is the observed throughput at which requests succeed, alongside the error details when they do not.

## The cost of treating every error alike

Consider a hypothetical queue that retries 1,000 blocked jobs four times after a spend cap is reached. It makes 4,000 extra attempts without getting those jobs through while access remains paused. That count excludes the original attempts; it is an illustration, not a measured provider bill. The operational cost includes waiting workers, noisy alerts and delayed diagnosis. Whether failed attempts incur charges depends on the provider and the failure, so a retry count should not be turned into a token-cost estimate without billing evidence.

A practical implementation records the status, provider error code and `retry-after` value, then routes the job by cause. For temporary throttling, wait at least the indicated interval and spread subsequent traffic. Bound the number of attempts and the total time a job may wait. For the tier spend cap, stop automatic retries and surface the resumption time or request a limit review.

Anthropic separately documents a user-set spend limit: reaching it normally returns HTTP 400 with `invalid_request_error`; Claude Code workspace limits can instead return a 429 with `retry-after`. A status code by itself is therefore a poor billing diagnosis. Check the provider's response and the account's configured limits before changing either the retry policy or the budget.
