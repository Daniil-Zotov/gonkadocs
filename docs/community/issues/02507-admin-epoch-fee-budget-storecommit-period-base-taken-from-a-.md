---
title: "#2507 — admin epoch-fee-budget: StoreCommit period base taken from a different rule than the chain charges"
source: https://github.com/gonka-ai/gonka/issues/2507
issue_number: 2507
synced_at: 2026-12-20T06:35:45Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    admin epoch-fee-budget: StoreCommit period base taken from a different rule than the chain charges
    <span class="issues-number">#2507</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-18 20:08 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-18 20:08 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
`storeCommitRates` in `decentralized-api/internal/server/admin/epoch_fee_budget.go` picks a different rule for the StoreCommit per-stage base than the chain charges with, so the setup report and `/admin/v1/epoch-fee-budget` can show a base of 0 while the chain charges the full base on the first commit of each stage.

The chain (`inference-chain/x/inference/keeper/fee_gas.go`, `ChargeStoreCommitGas`) takes the last rule for `MsgPoCV2StoreCommit` that has `Base` set, and falls back to the stored-delta rule only if no rule has one. The admin estimator walks the same rules but sets `baseRule` on every stored-delta rule as well as on every rule with `Base`, so a stored-delta rule without a base that comes after the rule carrying the base replaces it. `ResolvedPeriodBase` then falls back to the group base, which may be nil.

Example: rules for StoreCommit ordered as [static rule with `base.gas = 500000`, stored-delta rule without `base`]. This ordering passes params validation. The chain charges 500000 gas on the first commit of a stage; the estimator returns base 0, so the reported epoch fee budget is too low.

Current mainnet params do not hit this, because the base sits on the stored-delta rule. It needs a governance change of the fee rules to surface. Same code on `main` (92cde294f) and `upgrade-v0.2.18` (bef5b5d06).

Suggested fix: select the base rule exactly as `ChargeStoreCommitGas` does (last rule with `Base`, else the stored-delta rule), ideally through one shared helper used by both, plus a table test over rule orderings including the one above.

</div>

---

> 🔄 **Auto-synced** from [Issue #2507](https://github.com/gonka-ai/gonka/issues/2507) every hour.
