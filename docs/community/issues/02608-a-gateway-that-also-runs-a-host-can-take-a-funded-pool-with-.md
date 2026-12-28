---
title: "#2608 — A gateway that also runs a host can take a funded pool with its own spending"
source: https://github.com/gonka-ai/gonka/issues/2608
issue_number: 2608
synced_at: 2026-12-28T11:52:28Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    A gateway that also runs a host can take a funded pool with its own spending
    <span class="issues-number">#2608</span>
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
`applyAdditionalWorkCoins` splits a funded pool by signed execution cost, with no cap per host, creator or escrow. An allow-listed gateway that also runs a host can put genuine spending on that host's slot and take most of a sponsor's pool. Sampled validation does not help, because the requests and answers are genuine.

## Motivation
This was raised on [#2495](https://github.com/gonka-ai/gonka/pull/2495). Opening and settling an escrow requires `allowed_creator_addresses`, and settlement must come from the escrow creator. On mainnet that list is the gateway allow list. The path is latent while those gateways are trusted, and it is not a v0.2.18 release blocker. The fix is deferred to v0.2.19 so v0.2.18 can finish.

## Impact
- Who is affected: sponsors of an additional-work pool, and hosts that share that pool
- Is the effect network-wide or limited: limited to a pool whose matching settlements include a creator's own spend
- Likelihood: edge case; needs an allow-listed creator that also holds a slot, and an open pool
- Affected components: `inference-chain` settlement and additional-work accounting

## Detailed description
Path: the creator spends on its own host → settlement stores that cost on the slot → `applyAdditionalWorkCoins` pays `funds × value / total`.

A local-network run on the upgrade reported that from a 1,000 GNK pool, a creator that spent 80 GNK on its own host received 687.5 GNK on that host instead of 375.

Possible fixes for v0.2.19:
- cap the pool share that one escrow creator can direct
- split the pool by a measure a creator's own requests cannot raise
- or document that a sponsor funds a pool only if it trusts the approved gateways

Related: [#2495 discussion](https://github.com/gonka-ai/gonka/pull/2495#discussion_r5052249382), [local-network run](https://github.com/gonka-ai/gonka/pull/2495#issuecomment-8056101605), `proposals/additional-workcoins/README.md`.
</div>

---

> 🔄 **Auto-synced** from [Issue #2608](https://github.com/gonka-ai/gonka/issues/2608) every hour.
