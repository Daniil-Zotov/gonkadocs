---
title: "#2569 — [BUG] Pruning tests pass with the shared per-block budget, rotation or error isolation broken"
source: https://github.com/gonka-ai/gonka/issues/2569
issue_number: 2569
synced_at: 2026-12-25T14:53:28Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] Pruning tests pass with the shared per-block budget, rotation or error isolation broken
    <span class="issues-number">#2569</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-23 13:57 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-23 13:57 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

I found that the tests for bounded pruning in #1773 still pass when its per-block rules are broken. In #1773 all pruners of a block share one budget of 5000 items, the pruner that goes first changes with the block height, and a failing pruner does not stop the ones after it. Five separate changes that break these rules pass the existing tests.

## Motivation

These rules keep the pruning work of one block bounded and make sure every store gets its turn. Without a test that fails, a later change can break one of them and still pass CI.

## Impact

This affects developers who change the pruning code. The chain is not affected unless such a change is merged. If it is, one block can remove more than the budget allows, or a failing pruner can stop the pruners after it.

## Detailed description

- `TestPruneSharedBudgetPerBlock` uses two pruners capped at 2000 items each. Together they stay under 5000 even if the shared cap is removed.
- `TestPruneFailingPrunerDoesNotStopOthers` checks the result after ten blocks. Over several blocks the rotation can hide a loop that stops at the first error.
- No test checks that the epoch-0 pass takes its removals from the same budget.

On `7281fdb83` from #1773 I changed the shared cap, the rotation, the error handling, the budget accounting and the epoch-0 cap, one at a time. Each change passed the existing tests and was caught by the tests in #2235.

Related: #1773

Fix: #2235

</div>

---

> 🔄 **Auto-synced** from [Issue #2569](https://github.com/gonka-ai/gonka/issues/2569) every hour.
