---
title: "#2417 — BUG: Severity Low: dapi retry gas escalation never runs, re-queued txs are always broadcast as attempt 0"
source: https://github.com/gonka-ai/gonka/issues/2417
issue_number: 2417
synced_at: 2026-12-12T11:14:07Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    BUG: Severity Low: dapi retry gas escalation never runs, re-queued txs are always broadcast as attempt 0
    <span class="issues-number">#2417</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a> opened 2026-12-09 10:01 UTC</span>
    <span class="issues-meta-item">3 comments</span>
    <span class="issues-meta-item">Updated 2026-12-12 06:25 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span> <span class="issues-label" style="background-color: #4cbc0f; color: #24292f; border-color: #4cbc0f;">up-for-grabs</span> <span class="issues-label" style="background-color: #c2e0c6; color: #24292f; border-color: #c2e0c6;">Priority: Low</span></div>
</div>

<div class="issues-content" markdown="1">
## Summary

dapi counts retries in `txToSend.Attempts`, but `sendTxs` passes the inner `tx.TxInfo.Attempts` to `broadcastMessagesAtAttemptWithOpts`. Nothing on the send path sets that inner field, so **every retry is broadcast as attempt 0**.

As a result, the per-attempt gas raise added in #1129 never runs. Neither of its parts fires: the `estimateBatchGas` doubling and the BLS DKG multiplier. The observer also receives attempt 0, so each expiry restarts the count at 1.

## Where

All links are at `upgrade-v0.2.17` head `d82f639b4`.

- [`putOnRetry` L449](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L449) and [`putBatchOnRetry` L508](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L508) set only the outer `txToSend.Attempts`.
- [`requeue` L539](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L539) increments only the outer field.
- `sendTxs` passes the inner field to the broadcast at [L620](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L620) and [L632](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L632). At [L679](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L679) it hands the same field to the observer.
- The gas raise that never runs:
  - [`estimateBatchGas` L429](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/gas_estimate.go#L429);
  - the [BLS DKG loop at L962](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L962).
- The wiring is the same in the #1129 merge commit (`d7ed8c128`). The PR text says it threads "the retry count from the queue (`tx.TxInfo.Attempts`)".
- The counter lines are the same on `main`, `upgrade-v0.2.18` and `upgrade-v0.2.18-sdk` (L618/L630), and in the mainnet dapi `v0.2.16-post2`. The BLS DKG multiplier exists only on `upgrade-v0.2.17`.

## Observed on testnet

gonka-testnet-3, host 18225, `v0.2.17-testnet-8`, 2026-12-08 18:25–18:28 UTC.

Two BLS DKG txs for epoch 155 were re-sent from the retry queue: the verification tx 23 times and the dealing tx 18 times. Every attempt logged `attempt=0`, and both txs were dropped at their deadline.

```
2026/12/08 18:25:00 ERROR BLS gas simulate failed subsystem=Messages tx_id=c4d40b92-… error="… DKG for epoch 155 is not in dealing phase (current phase: DKG_PHASE_DISPUTING) …" attempt=0
2026/12/08 18:25:00 WARN retryable broadcast error, requeuing subsystem=Messages id=c4d40b92-…
2026/12/08 18:27:25 WARN tx expired by block deadline, dropping subsystem=Messages id=c4d40b92-… deadline=55734 currentHeight=55736
```

Here the retries failed because the DKG phase was over, not because of gas. The log shows only that the retry count does not reach the broadcast.

## Mainnet impact today

None observed.

- The api logs of 8 testnet hosts (testnet-3 and testnet-4) contain 0 "out of gas" lines. That count covers both rejections at broadcast and failures inside a block.
- At broadcast, out of gas can only come from the ante handler, because CheckTx does not run message handlers.
- An out of gas inside a block is never retried: `checkTxStatus` returns found for any result code ([L809-L813](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L809-L813)).

## Why the tests don't catch it

- `TestRequeue_*` in `tx_manager_test.go` check only the outer `Attempts`.
- `TestEstimateBatchGas_RetryMultiplier` passes the attempt to the estimator directly.
- No test runs `sendTxs` on a re-queued tx.

## Possible fixes

1. Pass the real retry count to the broadcast and to the observer.
2. Raise gas only after an out-of-gas error. If the doubling is wired as it is now, it has three side effects:
   - it fires on any retryable error ([`errors.go` L54-L90](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/errors.go#L54-L90)): connection errors, `rpc error`, a full mempool;
   - the fee (gasWanted × price) doubles with it;
   - HardwareDiff stops re-simulating on retries ([L939](https://github.com/gonka-ai/gonka/blob/d82f639b403a5b06dfb04a89f2f3c91a587ebd63/decentralized-api/cosmosclient/tx_manager/tx_manager.go#L939)).
3. Or remove the escalation code.
4. Regression test: run `sendTxs` with a mocked `BroadcastTxSync` that returns out of gas first and code 0 second. Assert that the second gasWanted is 2× the first.

## Repro

Add the test below to `decentralized-api/cosmosclient/tx_manager/`, then run:

```
cd decentralized-api
go test ./cosmosclient/tx_manager/ -run TestQA_ -v
```

- On `d82f639b4` both tests fail: expected 3, actual 0.
- If the counter is also written into `TxInfo` in `putOnRetry`, `putBatchOnRetry` and `requeue`, both pass, and so does the whole package.

```go
package tx_manager

import (
	"encoding/json"
	"testing"
	"time"

	"decentralized-api/internal/nats/server"

	"github.com/nats-io/nats.go"
	"github.com/stretchr/testify/require"
)

func lastOn(t *testing.T, js nats.JetStreamContext, stream string, out any) {
	sub, err := js.SubscribeSync(stream, nats.DeliverLast())
	require.NoError(t, err)
	defer sub.Unsubscribe()
	msg, err := sub.NextMsg(time.Second)
	require.NoError(t, err)
	require.NoError(t, json.Unmarshal(msg.Data, out))
}

func TestQA_AttemptReadByBroadcastAfterRequeue(t *testing.T) {
	_, js, _ := startTestNatsServerForTxManager(t)
	m := createTestManager(t, js)
	tx := &txToSend{TxInfo: txInfo{Id: "qa-requeue"}}
	for i := 0; i < 3; i++ {
		require.NoError(t, m.requeue(tx))
	}
	var got txToSend
	lastOn(t, js, server.TxsToSendStream, &got)
	require.Equal(t, 3, got.Attempts)
	require.Equal(t, 3, got.TxInfo.Attempts) // what sendTxs passes to the broadcast (:620/:632)
}

func TestQA_AttemptReadByObserverAfterRequeue(t *testing.T) {
	_, js, _ := startTestNatsServerForTxManager(t)
	m := createTestManager(t, js)
	tx := &txToSend{TxInfo: txInfo{Id: "qa-observe"}}
	for i := 0; i < 3; i++ {
		require.NoError(t, m.requeue(tx))
	}
	var queued txToSend
	lastOn(t, js, server.TxsToSendStream, &queued)
	require.NoError(t, m.putInfoToObserve(queued.TxInfo)) // as sendTxs does at :679
	var observed txInfo
	lastOn(t, js, server.TxsToObserveStream, &observed)
	require.Equal(t, 3, observed.Attempts)
}
```

</div>

---

## 💬 Comments (3)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a></span>
    <span class="issues-meta-item">commented 2026-12-09 10:03 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian  severity low, put on v0.2.18. Small change in dapi tx_manager, fits up-for-grabs.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/TheNetherWatcher">@TheNetherWatcher</a></span>
    <span class="issues-meta-item">commented 2026-12-11 07:57 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Starting work on this.</p>
<p>Plan is option 1 (carry the retry count into <code>TxInfo.Attempts</code> in <code>putOnRetry</code>/<code>putBatchOnRetry</code>/<code>requeue</code> so broadcast and observer see it) plus a regression test. I'll base on <code>upgrade-v0.2.18</code> since it's on that milestone.</p>
<p>One question: with option 1 alone the gas doubling fires on every retryable error (connection errors, full mempool), not just out-of-gas. Should I keep that as-is, or limit the escalation to out-of-gas retries (option 2)?</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a></span>
    <span class="issues-meta-item">commented 2026-12-11 13:40 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@TheNetherWatcher  thanks for picking this up.</p>
<p>Please go with option 2: raise gas only when the previous attempt failed with out of gas. The doubling was added for that case (see the gasRetryMultiplier comment), and doubling on connection errors or a full mempool would also double the fee for nothing.</p>
<p>One way: count out-of-gas retries separately and pass that count to the broadcast instead of Attempts. Attempts keeps counting every retry for maxAttempts and the observer. Then HardwareDiff also keeps re-simulating on retries that were not out of gas.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2417](https://github.com/gonka-ai/gonka/issues/2417) every hour.
