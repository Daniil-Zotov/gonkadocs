---
title: "#2382 — v0.2.17: group key validation signature runs out of gas, DKG never reaches SIGNED (bridge signing blocked)"
source: https://github.com/gonka-ai/gonka/issues/2382
issue_number: 2382
synced_at: 2026-12-10T09:47:01Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-closed"><svg viewBox="0 0 16 16"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"/></svg></span>
    v0.2.17: group key validation signature runs out of gas, DKG never reaches SIGNED (bridge signing blocked)
    <span class="issues-number">#2382</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Closed</span>
    <span class="issues-meta-item"><a href="https://github.com/maria-mitina">@maria-mitina</a> opened 2026-12-04 17:58 UTC</span>
    <span class="issues-meta-item">2 comments</span>
    <span class="issues-meta-item">Updated 2026-12-05 16:06 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span> <span class="issues-label" style="background-color: #f86c7a; color: #24292f; border-color: #f86c7a;">Priority: High</span></div>
</div>

<div class="issues-content" markdown="1">
**Version:** `v0.2.17-testnet-7` (`e206691be`, branch `upgrade-v0.2.17`). Observed on gonka-testnet-3 (3 validators) after the v0.2.17 upgrade at height 2452. Reproduced in epochs 8 and 9.

## Summary

After v0.2.17, DAPI sizes `MsgSubmitGroupKeyValidationSignature` with Simulate (#2218). Each validator simulates against a state with no partial signatures yet, so the estimate covers only storing one partial (~280k gas). In the block, the signature that crosses the threshold (t+1 = 51 slots) also aggregates the partials, verifies the result against the previous epoch key and writes the final signature (~515k gas). That signature runs out of gas and is reverted, and so does every later one that would cross the threshold.

DAPI does not retry a tx that failed on-chain, so the epoch's group key is never validated: the DKG stays `DKG_PHASE_COMPLETED` and never reaches `DKG_PHASE_SIGNED`.

On 0.2.16 the same message had a static 160,000,000 gas limit, so this could not happen.

## Evidence (testnet-3)

Tx links open the transaction in the testnet-3 dashboard.

Each validator holds about a third of the 100 slots (33 / 34 / 33), so the first signature in a block is below 51 slots and the second crosses it.

Epoch 8, height 2797:

| Validator | Slots | Result | gas_used / gas_wanted | Tx |
|---|---|---|---|---|
| A | 33 | code 0 | 192,833 / 282,445 | [`40055698…BA31`](http://xj7-5.s.filfox.io:19236/dashboard/gonka/tx/400556987663CFA26E7620E2C7C8681058839F3A7AB9C019FC45CD4FB592BA31) |
| B | 33 | code 11, out of gas | 514,349 / 282,436 | [`4D2EC4CA…4C6F`](http://xj7-5.s.filfox.io:19236/dashboard/gonka/tx/4D2EC4CA425531EE7DCFEE5380E2E2B7981878D53F97E29981C202D3AAE44C6F) |
| C | 34 | code 11, out of gas | 516,315 / 285,385 | [`126C069E…6895`](http://xj7-5.s.filfox.io:19236/dashboard/gonka/tx/126C069E90924AD0C88716FF9DDB1CB8C7E7E260F8CFDF57929C16E3C2DF6895) |

Epoch 9, height 3157:

| Validator | Slots | Result | gas_used / gas_wanted | Tx |
|---|---|---|---|---|
| B | 33 | code 0 | 192,667 / 282,196 | [`7AA0CC7B…2389`](http://xj7-5.s.filfox.io:19236/dashboard/gonka/tx/7AA0CC7BCAB4E481DEEF8A63640279B0D6A21DFE0F043F02A1315C20C1E02389) |
| C | 34 | code 11, out of gas | 516,155 / 285,145 | [`696DCE31…0068`](http://xj7-5.s.filfox.io:19236/dashboard/gonka/tx/696DCE31BBC65DF46ED98DEA371EFD85B141FEB63A584F04831675228DA50068) |
| A | 33 | code 11, out of gas | 514,195 / 282,205 | [`7C868DE0…D245`](http://xj7-5.s.filfox.io:19236/dashboard/gonka/tx/7C868DE06135AFBA965AD1A93240905D8B189327A27BB3A2A1B26B21C82AD245) |

DAPI log (validator B, epoch 8):

```
2026/12/04 17:03:25 ERROR checkTxStatus: tx failed on-chain subsystem=Messages txHash=4D2EC4CA425531EE7DCFEE5380E2E2B7981878D53F97E29981C202D3AAE44C6F code=11 codespace=sdk rawLog="out of gas in location: WritePerByte; gasWanted: 282436, gasUsed: 514349: out of gas"
```

Tx: [4D2EC4CA425531EE7DCFEE5380E2E2B7981878D53F97E29981C202D3AAE44C6F](http://xj7-5.s.filfox.io:19236/dashboard/gonka/tx/4D2EC4CA425531EE7DCFEE5380E2E2B7981878D53F97E29981C202D3AAE44C6F)

DAPI log (validator C, epoch 8):

```
2026/12/04 17:03:25 ERROR checkTxStatus: tx failed on-chain subsystem=Messages txHash=126C069E90924AD0C88716FF9DDB1CB8C7E7E260F8CFDF57929C16E3C2DF6895 code=11 codespace=sdk rawLog="out of gas in location: WritePerByte; gasWanted: 285385, gasUsed: 516315: out of gas"
```

Tx: [126C069E90924AD0C88716FF9DDB1CB8C7E7E260F8CFDF57929C16E3C2DF6895](http://xj7-5.s.filfox.io:19236/dashboard/gonka/tx/126C069E90924AD0C88716FF9DDB1CB8C7E7E260F8CFDF57929C16E3C2DF6895)

State after the round (epochs 8 and 9, 200+ blocks later):

```
dkg_phase DKG_PHASE_COMPLETED  valid_dealers [true, true, true]  group_public_key present  validation_signature none
```

The rest of the DKG is fine: dealer parts carry 51 commitments + 51 `commitment_proofs`, verification vectors are `[true, true, true]`, `requiredSlots=51`, `DKG completed successfully validDealersCount=3`. Dealer parts and verification vectors are also simulated (`gas_wanted` 2,280,313 and 796,525, ~67% used) and land fine, because their cost does not depend on the order in the block.

## Root cause

- `decentralized-api/cosmosclient/tx_manager/gas_estimate.go:452` `isBlsDkgSimGas` puts `MsgSubmitGroupKeyValidationSignature` on the Simulate path. The simulation runs against the pre-block state, where no partials exist.
- `inference-chain/x/bls/keeper/msg_server_group_validation.go:199-238`: once the collected slots reach the threshold, the handler aggregates the partials, verifies them against the previous epoch's group key, writes the signature and sets `DKG_PHASE_SIGNED`. Only the threshold-crossing signature pays for this, and the simulation never takes this path.
- `decentralized-api/cosmosclient/tx_manager/tx_manager.go:809-811`: an on-chain failure (code 11) is only logged. The gas retry multiplier applies to broadcast failures, so the out-of-gas signature is never resubmitted.

## Impact

- Ordinary chain txs, PoC, inference and devshard are not affected.
- Threshold signing is blocked for the whole epoch. `RequestThresholdSignature` uses the current epoch and accepts only `DKG_PHASE_SIGNED`, or `COMPLETED` after `completed_fallback_blocks` (`inference-chain/x/bls/keeper/threshold_signing.go:149-181`). With the fallback unset, `MsgRequestBridgeMint` and `MsgRequestBridgeWithdrawal` fail with `epoch <N> DKG is completed but not signed; completed fallback is disabled`. (From the code path; not yet triggered on testnet-3.)
- The chain of trust between epoch keys is broken at every affected epoch (no signature from the previous key).
- It repeats every epoch when the first partial in a block is below the threshold and the second crosses it, which is the normal case with a few validators of similar weight. On mainnet, with many validators, the threshold-crossing signature still pays the aggregation cost, so the same failure is expected whenever it is not the last one needed.

## Suggested fix

1. Size `MsgSubmitGroupKeyValidationSignature` for the threshold-crossing path: simulate with the aggregation included, add a fixed margin for aggregation + verification, or keep a static limit for this one message.
2. Resubmit DKG messages that fail on-chain with out of gas, using the existing gas retry multiplier, while the phase still accepts them.
3. Optionally, set `completed_fallback_blocks` on testnet so a missed validation does not block bridge signing for the whole epoch.

## Repro

1. Run a v0.2.17 chain with 3 validators of similar weight (each below 51 of 100 slots).
2. Wait for a DKG round after the upgrade.
3. Query `bls epoch-data <epoch>`: phase stays `DKG_PHASE_COMPLETED`, no `validation_signature`.
4. List txs at `disputing_phase_deadline_block + 1`: one `MsgSubmitGroupKeyValidationSignature` with code 0 (~193k gas), the others code 11 out of gas at ~515k used vs ~283k wanted.
5. Expected: the phase reaches `DKG_PHASE_SIGNED` in the same block, as on 0.2.16.

</div>

---

## 💬 Comments (2)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/maria-mitina">@maria-mitina</a></span>
    <span class="issues-meta-item">commented 2026-12-04 17:59 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian fyi</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/maria-mitina">@maria-mitina</a></span>
    <span class="issues-meta-item">commented 2026-12-05 16:06 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>closed in https://github.com/gonka-ai/gonka/commit/9aaf3375bd91bb29d9c4d51e444a347c06ff6e05</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2382](https://github.com/gonka-ai/gonka/issues/2382) every hour.
