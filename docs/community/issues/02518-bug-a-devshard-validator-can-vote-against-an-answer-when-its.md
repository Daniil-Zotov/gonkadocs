---
title: "#2518 — [BUG] A devshard validator can vote against an answer when its own node returns HTTP 404"
source: https://github.com/gonka-ai/gonka/issues/2518
issue_number: 2518
synced_at: 2026-12-23T23:14:09Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] A devshard validator can vote against an answer when its own node returns HTTP 404
    <span class="issues-number">#2518</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-20 01:24 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-20 01:24 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

I found that a devshard validator can vote to reject an answer even when its own node never ran the model. This happens when the validator repeats the request to check the original answer and gets HTTP 404 with a JSON error message.

## Motivation

The validator's node may no longer serve the model, or the request may reach an unknown URL. Neither tells the validator whether the executor, the host that produced the original answer, got it wrong.

## Impact

The executor can receive an incorrect vote. The protocol still applies its voting rules to decide the outcome.

## Detailed description

Start with a stored answer that includes token scores (`logprobs`). Have the validator's node return HTTP 404 with `{"detail":"Not Found"}` when asked to repeat the request.

The validator passes the 404 through without trying another node. In `common/validation/validation.go`, `ExecuteValidationWithPolicy` handles HTTP 400 and 422 separately but reads other 4xx responses as model output. The JSON above parses successfully and contains no token scores. Because only the original answer has scores, the validator marks it invalid without a second answer to compare it with.

Related: #1903, #2093

Fix: #1999

</div>

---

> 🔄 **Auto-synced** from [Issue #2518](https://github.com/gonka-ai/gonka/issues/2518) every hour.
