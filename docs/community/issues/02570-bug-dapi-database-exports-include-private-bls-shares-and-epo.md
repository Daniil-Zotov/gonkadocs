---
title: "#2570 — [BUG] DAPI database exports include private BLS shares and epoch seeds"
source: https://github.com/gonka-ai/gonka/issues/2570
issue_number: 2570
synced_at: 2026-12-25T06:26:21Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] DAPI database exports include private BLS shares and epoch seeds
    <span class="issues-number">#2570</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-23 13:57 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-24 18:57 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

I found that the DAPI admin database export includes private data used to set up BLS signatures. When the node has stored records from this process, the exported JSON contains both the private shares and the random seeds. It also contains the node's epoch seeds, which should stay private until the node claims its reward.

## Motivation

The admin handler describes the export as a snapshot of the node's dynamic configuration. An operator sharing that snapshot for troubleshooting could also share private data without realizing it.

## Impact

This affects operators of nodes that have those records at export time. Anyone who receives a copy of the snapshot also receives the private values. An empty table contributes no private values. Every node that has taken part in an epoch has an epoch seed in the export. The seed decides which inferences the node has to validate, so a copy taken before the claim shows which inferences the node will check.

## Detailed description

I traced the response to `ExportAllDb` in `sqlite_store.go`. It includes every user table and copies all columns from each row. The admin handler returns that result as JSON without removing the private fields.

Related: #2303, #2554, #2555

Fix: #2301

</div>

---

> 🔄 **Auto-synced** from [Issue #2570](https://github.com/gonka-ai/gonka/issues/2570) every hour.
