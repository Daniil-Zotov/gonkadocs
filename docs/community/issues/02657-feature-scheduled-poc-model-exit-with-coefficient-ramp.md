---
title: "#2657 — [FEATURE] Scheduled PoC model exit with coefficient ramp"
source: https://github.com/gonka-ai/gonka/issues/2657
issue_number: 2657
synced_at: 2027-01-02T01:17:47Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [FEATURE] Scheduled PoC model exit with coefficient ramp
    <span class="issues-number">#2657</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/Aktum1">@Aktum1</a> opened 2027-01-01 09:58 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2027-01-01 09:58 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Problem

MiniMaxAI/MiniMax-M2.7 is pinned at `coeff_min = coeff_max = 0.3024`. The adaptive controller cannot walk that coefficient to zero, and a zero coefficient is rejected. On ranking epoch 499 the model holds about 84% of PoC weight and about 81% of host-table rewards, while serving about 15% of summary-table tokens. The ranking table counts hosts, requests, tokens and rewards, not unique end users.

Discussion: https://github.com/gonka-ai/gonka/discussions/2656

## Proposal

Add `poc_params.model_exit_schedules`. One params vote stores a schedule. Each PoC start lowers the pinned coefficient by `1/steps` of the snapshot and redistributes the freed target share. When the next step would be zero, the chain removes the model and deletes the governance model.

The upgrade writes an empty list and does not start the MiniMax schedule. A later vote can use `steps = 10` and replacement `deepseek-ai/DeepSeek-V4-Flash-0731`.

Rejected alternative: repeated `MsgUpdateParams` votes that lower `coeff_min`/`coeff_max` by 5% per epoch. That cannot reach zero, and it does not remove the model.

## Affected components

- inference-chain
- testermint
- docs

## Compatibility and upgrade impact

New protobuf field `poc_params.model_exit_schedules`. The v0.2.18 scaffold writes an empty list. Live params stay unchanged until governance stores a schedule. Spec: `proposals/model-exit/README.md`.

## Expected improvement and how it is measured

After a MiniMax schedule vote, ranking coefficient history should show the ten pinned steps, then MiniMax should leave the PoC model list. MiniMax reward share should fall with the coefficient and go to the remaining models after exit.

## Proposal discussion or external feedback

https://github.com/gonka-ai/gonka/discussions/2656

</div>

---

> 🔄 **Auto-synced** from [Issue #2657](https://github.com/gonka-ai/gonka/issues/2657) every hour.
