---
title: "#2507 — [BUG] admin epoch-fee-budget: StoreCommit period base taken from a different rule than the chain charges"
source: https://github.com/gonka-ai/gonka/issues/2507
issue_number: 2507
synced_at: 2026-12-29T04:42:38Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] admin epoch-fee-budget: StoreCommit period base taken from a different rule than the chain charges
    <span class="issues-number">#2507</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-18 20:08 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-28 13:01 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

The admin epoch fee budget can report a StoreCommit period base of 0 while the chain charges the full base on the first commit of each PoC stage, because `storeCommitRates` picks the base rule differently from the chain.

## Motivation

The setup report and `/admin/v1/epoch-fee-budget` are what an operator reads to fund the account that pays these fees. Current mainnet params do not trigger the difference, but an ordinary governance change of the fee rules would, and the estimate would then be too low with no error.

## Impact

- Who is affected (hosts, developers, validators): hosts, through the operator-facing estimate only; the fee the chain charges is correct.
- Is the effect network-wide or limited: every node that runs this `decentralized-api`, once the fee rules have the triggering order.
- Likelihood (common, intermittent, or edge case): edge case; needs `base` on a `MsgPoCV2StoreCommit` rule listed before a stored-delta rule without `base`.
- Affected components: `decentralized-api/internal/server/admin`.

## Detailed description

- The chain (`Keeper.ChargeStoreCommitGas` in `inference-chain/x/inference/keeper/fee_gas.go`) takes the last `MsgPoCV2StoreCommit` rule that sets `base`, and falls back to the stored-delta rule only if no rule sets one.
- The estimator (`storeCommitRates` in `decentralized-api/internal/server/admin/epoch_fee_budget.go`) assigns the base rule on every stored-delta rule as well as on every rule with `base`, so a later stored-delta rule without `base` replaces the one that carries it. `ResolvedPeriodBase` then falls back to the group base, which may be nil or zero.
- Reproduce: order the StoreCommit rules as a static rule with `base.gas = 500000`, then a stored-delta rule without `base`. The order passes params validation; the chain charges 500000 gas on the first commit of a stage and the estimator returns base 0.
- Same code on `main` (214728f71) and `upgrade-v0.2.18` (0ab1dbe6c).
- Suggested fix: select the base rule exactly as `ChargeStoreCommitGas` does. A table test over rule orderings is in #2509.

</div>

---

> 🔄 **Auto-synced** from [Issue #2507](https://github.com/gonka-ai/gonka/issues/2507) every hour.
