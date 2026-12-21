---
title: "#2517 — [BUG] Devshard docs misstate when validation credits reset and when they are spent"
source: https://github.com/gonka-ai/gonka/issues/2517
issue_number: 2517
synced_at: 2026-12-21T09:09:08Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] Devshard docs misstate when validation credits reset and when they are spent
    <span class="issues-number">#2517</span>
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

I found two misleading rules in `devshard/docs/validation-credits.md`. The guide says each process has its own balance and loses it on restart. It also says sending a validation request spends a credit, including on retries.

## Motivation

A validation credit lets a host check an inference for a particular model. When several processes serve the same participant address, one can earn a credit and another can take over validation.

## Impact

Host operators using Postgres may expect validation to stop after a restart even when credits remain. Operators using either Postgres or SQLite may also overcount the credits spent on failed requests.

## Detailed description

With SQLite, each process keeps its balance in memory. With Postgres, replicas share a balance per participant and model. A replica can use an unexpired credit even after the process that earned it stops. See `TestPostgres_ValidationCreditsAreSharedAcrossPools`.

The engine reserves one credit before choosing a node and keeps it across retries. Any response below 500 spends it, 3xx and 4xx included. If all attempts end in 5xx responses, connection errors or timeouts, the engine returns the credit with its original expiry. For example, `TestValidationDispatchSpendsOneCreditPerAnswer` shows that a 503 followed by a 200 costs one credit, while a series of 503s costs none.

Fix: #1981

</div>

---

> 🔄 **Auto-synced** from [Issue #2517](https://github.com/gonka-ai/gonka/issues/2517) every hour.
