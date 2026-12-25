---
title: "#2458 — [BUG] dapi retry gas escalation never runs, re-queued txs are always broadcast as attempt 0"
source: https://github.com/gonka-ai/gonka/issues/2458
issue_number: 2458
synced_at: 2026-12-25T20:39:04Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-closed"><svg viewBox="0 0 16 16"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"/></svg></span>
    [BUG] dapi retry gas escalation never runs, re-queued txs are always broadcast as attempt 0
    <span class="issues-number">#2458</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Closed</span>
    <span class="issues-meta-item"><a href="https://github.com/TheNetherWatcher">@TheNetherWatcher</a> opened 2026-12-15 21:50 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-24 19:45 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
Re-filed from #2417, which now returns a 404.

## Summary
When the dapi tx manager retries a transaction from its queue, it always broadcasts it as attempt 0. The gas increase meant for retries never runs, so a transaction that ran out of gas is sent again with the same gas.

## Motivation
`estimateBatchGas` doubles gas per retry so that a transaction with an underestimated gas limit eventually fits. Queued retries never reach that code. #2417 was triaged as low severity for v0.2.18.

## Impact
- Who is affected (hosts, developers, validators): hosts running `decentralized-api`
- Is the effect network-wide or limited: limited to the node sending the transaction
- Likelihood (common, intermittent, or edge case): edge case, it needs a transaction whose first gas estimate is too low
- Affected components: `decentralized-api` tx manager

## Detailed description
There are two counters, `txToSend.Attempts` and `TxInfo.Attempts`:

- `putOnRetry`, `putBatchOnRetry` and `requeue` only update `txToSend.Attempts` ([tx_manager.go#L447](https://github.com/gonka-ai/gonka/blob/0eab79344658950db8040d91dcbf050ea9c8db65/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L447), [#L506](https://github.com/gonka-ai/gonka/blob/0eab79344658950db8040d91dcbf050ea9c8db65/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L506), [#L537](https://github.com/gonka-ai/gonka/blob/0eab79344658950db8040d91dcbf050ea9c8db65/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L537)).
- `sendTxs` passes `TxInfo.Attempts` to the broadcast ([#L618](https://github.com/gonka-ai/gonka/blob/0eab79344658950db8040d91dcbf050ea9c8db65/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L618), [#L630](https://github.com/gonka-ai/gonka/blob/0eab79344658950db8040d91dcbf050ea9c8db65/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L630)), which is still 0.
- `estimateBatchGas` doubles gas once per attempt ([gas_estimate.go#L404](https://github.com/gonka-ai/gonka/blob/0eab79344658950db8040d91dcbf050ea9c8db65/decentralized-api/cosmosclient/tx_manager/gas_estimate.go#L404)), so with 0 it never does.

To reproduce, make a queued transaction fail with out of gas and compare the `gasWanted` of the next broadcast: it is the same. I reproduced this in unit tests with a mocked RPC, not on a live network.

**Expected behavior**, as agreed with @pavel-millcreek in #2417: raise gas only when an earlier attempt ran out of gas. Connection errors and a full mempool should not raise gas or the fee. `Attempts` should keep counting every retry for `maxAttempts`.

#2457 implements this.

</div>

---

> 🔄 **Auto-synced** from [Issue #2458](https://github.com/gonka-ai/gonka/issues/2458) every hour.
