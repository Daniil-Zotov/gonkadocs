---
title: "#2581 — [BUG] Devshard skips the vote threshold when the first invalid vote opens a challenge"
source: https://github.com/gonka-ai/gonka/issues/2581
issue_number: 2581
synced_at: 2026-12-25T14:53:23Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] Devshard skips the vote threshold when the first invalid vote opens a challenge
    <span class="issues-number">#2581</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-24 09:49 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-24 09:49 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

I found that Devshard counts the first vote against a finished inference but leaves the result under dispute even when one side already has enough votes to decide it. The threshold check waits for a vote from another address.

## Motivation

Each address votes once, with a weight equal to the number of slots it holds. The host that ran the inference cannot vote on its own result. In a group with just two addresses, the first vote is also the only possible vote.

## Impact

If the vote against the result exceeds the threshold and nobody else votes, settlement closes the record as `Challenged`. The cost stays credited to the executing host instead of returning to the user's escrow balance. In larger groups, other eligible hosts that have yet to vote must still check the result while the dispute stays open.

## Detailed description

Consider a group of 16 slots with the default threshold of 8. During the initial validation round (Phase A), a host with 9 slots marks the result invalid. I expect the record to become `Invalidated`. Instead, `applyValidation` in `devshard/state/machine.go` adds 9 to the weight against the result and opens a challenge without checking either total.

The same thing happens if 9 slots have already voted in favor and a host with 1 slot votes against. The record stays `Challenged` instead of becoming `Validated`. Rebuilding the records from the transaction journal in `devshard/state/seal.go` gives the same unresolved status in both cases.

Related: #948, #1977, #1368, #1570, #2407

Fix: #2433

</div>

---

> 🔄 **Auto-synced** from [Issue #2581](https://github.com/gonka-ai/gonka/issues/2581) every hour.
