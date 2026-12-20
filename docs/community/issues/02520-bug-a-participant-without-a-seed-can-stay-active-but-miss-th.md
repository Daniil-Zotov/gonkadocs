---
title: "#2520 — [BUG] A participant without a seed can stay active but miss the new epoch group"
source: https://github.com/gonka-ai/gonka/issues/2520
issue_number: 2520
synced_at: 2026-12-20T22:33:19Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] A participant without a seed can stay active but miss the new epoch group
    <span class="issues-number">#2520</span>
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

I found that when the chain carries an inference node into the next epoch, it can list the node's operator as active even if the operator submitted no random seed for that epoch. The chain then skips the operator when it builds the epoch group.

## Motivation

The chain uses the active list to start generating the shared signing key for the epoch. That list can include a participant the epoch group rejected.

## Impact

This affects operators whose nodes carry over from the previous epoch. Their address can appear in the active list while the chain logs `ILLEGAL STATE. Participant seed is nil` for the same address.

## Detailed description

In `chainvalidation.go`, `computeNewWeights` skips new Proof of Compute submissions when the seed is missing. For a node carried over from the previous epoch, it logs a warning and keeps the participant.

To see the mismatch, consider two operators. One has only a carried-over node and no new seed. The other has a newly validated node and a seed. Both nodes receive model assignments and retain positive weight. With a newly validated node present, the chain keeps this list instead of rebuilding it from the previous epoch.

In `module.go`, the chain saves both addresses as active. Then `addEpochMembers` skips the first operator, but `InitiateBLSKeyGeneration` still receives both.

Fix: #2018

</div>

---

> 🔄 **Auto-synced** from [Issue #2520](https://github.com/gonka-ai/gonka/issues/2520) every hour.
