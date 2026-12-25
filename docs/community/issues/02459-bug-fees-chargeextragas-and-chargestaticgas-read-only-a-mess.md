---
title: "#2459 — [BUG] fees: `chargeExtraGas` and `ChargeStaticGas` read only a message's first fee rule"
source: https://github.com/gonka-ai/gonka/issues/2459
issue_number: 2459
synced_at: 2026-12-25T06:26:56Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] fees: `chargeExtraGas` and `ChargeStaticGas` read only a message's first fee rule
    <span class="issues-number">#2459</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/EazyHood">@EazyHood</a> opened 2026-12-16 02:42 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-16 02:42 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

At `release/v0.2.17` (`f808d83`), a message can carry several fee rules, one per func kind, and #2444 builds on that: `chargeMsgBytesGas` finds the `msg_bytes` rule wherever it sits among a message's rules (`x/inference/keeper/fee_gas.go:133`). Two other charge paths read only the first rule, through `RuleForTypeURL` (`x/inference/types/fee_params.go:730`), so a params update that puts another rule first can skip the charge of a rule that `FeeParams.Validate` accepted. Separately, `Validate` accepts a `static` rule on any fee-grouped message, but only two messages charge it.

## Motivation

#2444 makes two rules on one message a supported setup: `chargeMsgBytesGas` finds a `msg_bytes` rule "wherever it sits among the rules of that type" (`fee_gas.go:131-132`). The other two charge paths still depend on rule order, and v0.2.17 brings multi-rule messages, `static` and `msg_bytes` to mainnet if proposal 124 passes. A later params update that lists a `msg_bytes` rule ahead of the existing rule of `MsgSubmitHardwareDiff` or `MsgSubmitNewParticipant` would skip that rule's charge, and `Validate` would not catch it. I raised the same gap on `upgrade-v0.2.17` in #2326 (item 2 of my v0.2.17 review in #2036). That PR's one-rule-per-type_url check no longer fits after #2444, so I'm closing it and tracking the problem here.

## Impact

- Who is affected: fee accounting on the chain. Senders of the affected messages pay less gas than the params say.
- Network-wide or limited: network-wide, but only after a governance params update (`MsgUpdateParams`) installs such a tree.
- Likelihood: edge case. Mainnet's tree today has one rule each for `MsgPoCV2StoreCommit` and `MsgSubmitHardwareDiff`, and the tree the v0.2.17 upgrade writes has one rule per message outside StoreCommit, whose charge path (`ChargeStoreCommitGas`) already walks every rule.
- Affected components: `x/inference/keeper/fee_gas.go`, `x/inference/types/fee_params.go`.

## Detailed description

Charge paths at `release/v0.2.17` (paths under `inference-chain/`):

- `chargeExtraGas` (`fee_gas.go:39`) reads the first rule. It serves the `stored_bytes` rule of `MsgSubmitHardwareDiff` (`msg_server_submit_hardware_diff.go:101`) and `repeated_len` rules in the ante (`ChargeMessageRuleGas`, called by `FeeGroupRepeatedLenDecorator` in `app/ante_fee.go`).
- `ChargeStaticGas` (`fee_gas.go:263`) reads the first rule. Only the `MsgSubmitNewParticipant` handler calls it (`msg_server_submit_new_participant.go:45`).
- `chargeMsgBytesGas` and `ChargeStoreCommitGas` walk every rule.

Trees that pass `Validate` and charge less than they say:

1. A `msg_bytes`, `static` or func-less rule placed ahead of a message's `stored_bytes` or `repeated_len` rule. `chargeExtraGas` reads the first rule, its rate is 0, and the per-byte or per-item charge is skipped.
2. A `msg_bytes` or func-less rule placed ahead of the `MsgSubmitNewParticipant` `static` rule. The 500,000 gas creation charge (`NewParticipantGas`) is skipped.
3. A `static` rule on any message other than `MsgPoCV2StoreCommit` and `MsgSubmitNewParticipant`. `validateMsgGasRuleFunc` accepts it, and nothing charges it.

To reproduce: in a keeper test, put a `msg_bytes` rule for `MsgSubmitHardwareDiff` ahead of its `stored_bytes` rule (the default 100 gas per kB) in the `epoch` group. `FeeParams.Validate` accepts the tree, and `ChargeExtraGas` with a byte count of 1,000 consumes no `fee_group_extra` gas; with the two rules swapped, the same call consumes 100.

A fix that keeps #2444's design: `chargeExtraGas` and `ChargeStaticGas` pick the rule of their own kind from `RulesForTypeURL`, as `chargeMsgBytesGas` and `ChargeStoreCommitGas` do, and `validateMsgGasRuleFunc` accepts `static` only on the two messages whose handlers charge it. The tree the v0.2.17 upgrade writes would charge the same under that fix. I can open it against the v0.2.18 line once that line carries v0.2.17.

</div>

---

> 🔄 **Auto-synced** from [Issue #2459](https://github.com/gonka-ai/gonka/issues/2459) every hour.
