---
title: "#2521 — [BUG] The host event feed misses all but the first escrow or maintenance event of each kind"
source: https://github.com/gonka-ai/gonka/issues/2521
issue_number: 2521
synced_at: 2026-12-24T18:56:42Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] The host event feed misses all but the first escrow or maintenance event of each kind
    <span class="issues-number">#2521</span>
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

I found that hosts can miss a maintenance cancellation when the chain cancels several reservations in one block. The same problem affects transactions that create several escrows, settle several escrows, or schedule several maintenance windows.

## Motivation

When maintenance is disabled, the chain cancels reservations as they come due. If two maintenance windows start at the same block, the chain can cancel both while only the host listed first gets a cancellation notice through `GetHostEvents`.

## Impact

Hosts that rely on this feed can miss changes to their own maintenance schedule or the creation or settlement of an escrow they participate in. Reading the feed again cannot recover an event the listener never recorded.

## Detailed description

In `TestHostEvents_LifecycleMaintenanceCanceled_NewBlock`, supply two cancellations in the same block notification. Put another participant's reservation first and the local host's second. I expect one local cancellation. The listener checks the first participant, skips that cancellation and returns with no entry for the local host.

For transactions, `BlockObserver` groups repeated values by event type and field. The handlers in `escrow_events.go` and `maintenance_events.go` use `firstAttr`, which reads only the first value in each list.

Fix: #2151

</div>

---

> 🔄 **Auto-synced** from [Issue #2521](https://github.com/gonka-ai/gonka/issues/2521) every hour.
