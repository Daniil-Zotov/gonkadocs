---
title: "#2571 — [BUG] Gonka can refund a bridge transfer that Ethereum may still accept"
source: https://github.com/gonka-ai/gonka/issues/2571
issue_number: 2571
synced_at: 2026-12-24T23:35:32Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] Gonka can refund a bridge transfer that Ethereum may still accept
    <span class="issues-number">#2571</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-23 13:57 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-23 13:57 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

I found that Gonka can refund a transfer when its signing request expires, even if signers have already published parts of the signature. Expiry on Gonka does not establish that the Ethereum bridge will reject the transfer.

## Motivation

A refund should mean the original transfer can no longer go through. Otherwise, the two chains can disagree about who holds the funds.

## Impact

Bridge users could be left with tokens that lack backing if Ethereum accepts a mint or withdrawal after Gonka has refunded it. This depends on whether the operation still has valid authorization on Ethereum.

## Detailed description

I checked both automatic refunds and manual cancellations. Neither takes account of partial signatures published during earlier attempts. A retry clears the previous attempt's partial signatures from the request.

For a mint, Gonka returns the funds held as collateral. For a withdrawal, it issues the user's wrapped tokens again. In both cases, a successful refund removes the pending record on Gonka.

Related: #1080, #1836

Fix: #2302

</div>

---

> 🔄 **Auto-synced** from [Issue #2571](https://github.com/gonka-ai/gonka/issues/2571) every hour.
