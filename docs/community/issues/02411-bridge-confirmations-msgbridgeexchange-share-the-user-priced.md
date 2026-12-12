---
title: "#2411 — Bridge confirmations (MsgBridgeExchange) share the user-priced bridge fee group instead of being a network duty"
source: https://github.com/gonka-ai/gonka/issues/2411
issue_number: 2411
synced_at: 2026-12-12T11:14:17Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Bridge confirmations (MsgBridgeExchange) share the user-priced bridge fee group instead of being a network duty
    <span class="issues-number">#2411</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/maria-mitina">@maria-mitina</a> opened 2026-12-08 13:20 UTC</span>
    <span class="issues-meta-item">1 comment</span>
    <span class="issues-meta-item">Updated 2026-12-08 13:22 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #a2eeef; color: #24292f; border-color: #a2eeef;">enhancement</span></div>
</div>

<div class="issues-content" markdown="1">
## Summary

`MsgBridgeExchange` (validator confirmations of Ethereum deposits and WGNK burns) is in the `bridge` fee group, together with the user messages `MsgRequestBridgeWithdrawal`, `MsgRequestBridgeMint` and `MsgRegisterBridgeKeyLink`. It is not in `IsNetworkDuty`.

Today confirmations cost nothing only because `bridge` is not in `enabled_fee_groups`. If governance enables the `bridge` group to price the user messages, validators start paying for every confirmation from their cold→warm fee grant. A grant that runs dry would then stall deposits and WGNK releases, the same way a dry grant already zeroes PoC weight.

## Where

- `inference-chain/x/inference/types/fee_groups.go`: `MessageFeeGroups` maps `MsgBridgeExchange` to `FeeGroupBridge`; `IsNetworkDuty` doesn't list it.
- `MsgBridgeExchange` is validator-only: `CheckPermission(..., ActiveParticipantPermission, PreviousActiveParticipantPermission)`. It's built only by the DAPI `BridgeQueue` and sent by the warm key through `MsgExec`.

## Observed (gonka-testnet-3, v0.2.17-testnet-8)

A Sepolia USDC deposit was confirmed by 3 validators in block 51859, each through `MsgExec`, fee `[]`, events `use_feegrant` / `update_feegrant`. The confirmation that reached majority also ran the wrapped-token instantiate and mint (gas_used 335,096), unpriced. That's consistent with the `wasm` group pricing only user-submitted `/cosmwasm.wasm.*` messages, so it isn't a #2218 regression.

## Question / proposal

Is keeping the `bridge` group disabled the intended long-term state? If not, move `MsgBridgeExchange` into `IsNetworkDuty`, like the PoC/DKG duties, so user bridge messages can be priced without charging validators for confirmations.

</div>

---

## 💬 Comments (1)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/maria-mitina">@maria-mitina</a></span>
    <span class="issues-meta-item">commented 2026-12-08 13:22 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian @GLiberman </p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2411](https://github.com/gonka-ai/gonka/issues/2411) every hour.
