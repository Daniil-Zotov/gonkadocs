---
title: "#2613 — [FEATURE] devshard gateway: report the time to first content of finished answers in the accounting API"
source: https://github.com/gonka-ai/gonka/issues/2613
issue_number: 2613
synced_at: 2027-01-01T02:53:10Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [FEATURE] devshard gateway: report the time to first content of finished answers in the accounting API
    <span class="issues-number">#2613</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-27 21:00 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-29 13:09 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Problem

The gateway accounting API reports response time and output tokens per host and model per epoch (`response_ms_total`, `response_attempts`, `response_output_tokens`, added in #2364). It does not report the time to first content of those same finished answers, so the output speed after the first content cannot be computed from it.

The existing `first_content_ms_total` cannot be subtracted from `response_ms_total` to get it, because the two cover different sets of attempts: `first_content_ms_total` counts every attempt that streamed content, including ones that never finished an answer, while the response fields count only finished answers that have a response time and output tokens.

This affects anyone who reads these statistics to compare how fast hosts generate output: the only rate they can compute today, `response_output_tokens / response_ms_total`, also includes the host's queue wait and prefill.

## Proposal

Add two fields beside the response fields, wherever those appear: `response_first_content_ms_total` and `response_first_content_attempts`. They are summed over exactly the attempts the response fields count, in the same step. An answer that streamed no content counts in `response_attempts` and not in `response_first_content_attempts`, so a reader subtracts the two sums only when the two counts are equal, and then gets output tokens per second after first content as `response_output_tokens / (response_ms_total - response_first_content_ms_total) * 1000`.

Rejected: subtracting the existing `first_content_ms_total`, for the reason above.

## Affected components

devshard gateway

## Compatibility and upgrade impact

No consensus state, parameters, protobuf messages, signed bytes, wire formats between host and gateway or ML node endpoints change. The JSON change is additive. The accounting store gains two columns in `accounting_response`, added when the store opens, with 0 for existing rows, so no stored data is discarded. Rows stored before the upgrade have no first content, so sums that include them have `response_first_content_attempts` below `response_attempts`. The rollout needs only a gateway upgrade.

</div>

---

> 🔄 **Auto-synced** from [Issue #2613](https://github.com/gonka-ai/gonka/issues/2613) every hour.
