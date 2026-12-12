---
title: "#2412 — Preserved participant keeps full weight while its ML node is down during PoC"
source: https://github.com/gonka-ai/gonka/issues/2412
issue_number: 2412
synced_at: 2026-12-12T11:14:07Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Preserved participant keeps full weight while its ML node is down during PoC
    <span class="issues-number">#2412</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/maria-mitina">@maria-mitina</a> opened 2026-12-08 14:58 UTC</span>
    <span class="issues-meta-item">1 comment</span>
    <span class="issues-meta-item">Updated 2026-12-12 06:22 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #f86c7a; color: #24292f; border-color: #f86c7a;">Priority: High</span></div>
</div>

<div class="issues-content" markdown="1">
## Summary

A participant sampled as **preserved** for a PoC keeps its full previous weight and voting power, even when its ML node is down for the entire PoC. Nothing checks that the preserved node actually served inference.

## Observed (gonka-testnet-4, v0.2.17-testnet-8, epoch 8, PoC start 2680)

- Allocation sampled one participant's only ML node as preserved: `samplePreservedForModel achieved_weight=7385 num_preserved=1`.
- That participant's ML node container was paused before PoC generation and stayed paused. Its DAPI reported `node1 FAILED`.
- At `set_new_validators` (2805): `ComputeNewWeights: Added preserved-only participant … preservedWeight=7385`.
- Its voting power stayed at 16,616 (unchanged) from h 2809, while the 3 PoC miners' power was recomputed.

## Impact

A participant that is down keeps full weight and consensus power for the epoch whenever it's sampled as preserved, and can sit out a PoC without losing anything. Unless something later penalizes it for missed inferences, this is a gap.

## Question / proposal

Should preserved weight depend on the node actually serving inference during the PoC (for example, its inference/validation activity in the window, or a liveness signal), and drop to zero or be penalized otherwise?

</div>

---

## 💬 Comments (1)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/maria-mitina">@maria-mitina</a></span>
    <span class="issues-meta-item">commented 2026-12-08 14:59 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian there is another issue to revise the preserved participant algorithm in the backlog. this one is a bug that could be linked to the other ticket</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2412](https://github.com/gonka-ai/gonka/issues/2412) every hour.
