---
title: "#2607 — Funded-pool weight uses signed Cost even when the slot assigned no work"
source: https://github.com/gonka-ai/gonka/issues/2607
issue_number: 2607
synced_at: 2026-12-28T11:52:29Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Funded-pool weight uses signed Cost even when the slot assigned no work
    <span class="issues-number">#2607</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/a-kuprin">@a-kuprin</a> opened 2026-12-27 09:25 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-27 09:25 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span> <span class="issues-label" style="background-color: #12a6e8; color: #24292f; border-color: #12a6e8;">Priority: Medium</span> <span class="issues-label" style="background-color: #1d27b4; color: #ffffff; border-color: #1d27b4;">protocol</span></div>
</div>

<div class="issues-content" markdown="1">
## Summary
`SettleDevshardEscrow` credits each slot's signed `Cost` to the additional-work pool. `ValidateDevshardSettlementAccounting` bounds only `cost + fees <= escrow.Amount`, and a v7 settlement may carry `Cost` on a slot with `Assigned = 0`. The pool share is therefore not tied to assigned work.

## Motivation
This was raised on [#2495](https://github.com/gonka-ai/gonka/pull/2495). Opening and settling an escrow requires `allowed_creator_addresses`, and settlement must come from the escrow creator. On mainnet that list is the gateway allow list. The path is latent while those gateways are trusted, and it is not a v0.2.18 release blocker. The fix is deferred to v0.2.19 so v0.2.18 can finish.

## Impact
- Who is affected: sponsors of an additional-work pool, and hosts whose honest cost is compared with the signed `Cost`
- Is the effect network-wide or limited: limited to a pool whose matching settlements include a fabricated `Cost`
- Likelihood: edge case; needs an allow-listed creator, a quorum of slot signatures, and an open pool
- Affected components: `inference-chain` settlement and additional-work accounting

## Detailed description
Path: `MsgCreateDevshardEscrow` → `MsgSettleDevshardEscrow` → `addWorkValue(..., hs.Cost)` → `applyAdditionalWorkCoins`.

The chain takes `Cost` from the signed settlement. Nothing on that entry ties `Cost` to `Assigned`, `Missed`, `Invalid` or `Finished`. A v7 `Assigned` of 0 is accepted, so fees can equal the create fee while `Cost` is still credited to the pool.

Possible fixes for v0.2.19:
- count a slot's `Cost` toward the pool only up to the work priced for it
- refuse a v7+ settlement that carries `Cost` on a slot with `Assigned = 0`
- or keep the rule and write the acceptance down

Related: [#2495 discussion](https://github.com/gonka-ai/gonka/pull/2495#discussion_r5059864094), `proposals/additional-workcoins/README.md`.
</div>

---

> 🔄 **Auto-synced** from [Issue #2607](https://github.com/gonka-ai/gonka/issues/2607) every hour.
