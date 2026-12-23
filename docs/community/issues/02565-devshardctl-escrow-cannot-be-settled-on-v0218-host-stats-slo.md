---
title: "#2565 — devshardctl: escrow cannot be settled on v0.2.18, host_stats slots are not sorted"
source: https://github.com/gonka-ai/gonka/issues/2565
issue_number: 2565
synced_at: 2026-12-23T17:57:56Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-closed"><svg viewBox="0 0 16 16"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"/></svg></span>
    devshardctl: escrow cannot be settled on v0.2.18, host_stats slots are not sorted
    <span class="issues-number">#2565</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Closed</span>
    <span class="issues-meta-item"><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a> opened 2026-12-23 11:35 UTC</span>
    <span class="issues-meta-item">6 comments</span>
    <span class="issues-meta-item">Updated 2026-12-23 14:36 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span></div>
</div>

<div class="issues-content" markdown="1">
**Update (14:10 UTC):** `devshardctl` is not used in production and is not in `devshard/v7`, so this does not block the release and the chain needs no fix. What stays: 7 red Integration tests in `upgrade-v0.2.18` that still run through it, fix in #2573.

**Version:** `upgrade-v0.2.18` at `12bf27479` (#2092), testnet-3, heights 82755 to 83295, 2026-12-23 10:32 to 11:23 UTC. Mainnet runs v0.2.17, there the chain accepts any order.

## Summary
- **After #2092 `devshardctl` cannot settle its escrows.** The tx fails with `host_stats slot_id N is not strictly increasing`.
- The chain now requires `host_stats` in slot order for every devshard version. The #2092 description lists this rule under v7 and later. `devshardctl` serves versions below v7 and writes the slots in Go map order.
- 7 tests in 5 Integration classes fail on this, 6 of them passed before the merge.

## Impact
- Affected: `devshardctl` in every `release/devshard/*` tag from v2.0.0 to v6.1.0, in `release/gateway/v4.1.0` to `v5.0.0` and in `upgrade-v0.2.18`. Mainnet approves versions v6 and v6.1 (checked 2026-12-18), so there it concerns `devshardctl` v6.0.0 and v6.1.0.
- Not affected: the new gateway (`devshard/cmd/gateway` in `release/gateway/v6.0.1` to `v6.1.1`), it sorts the slots. On mainnet all 105 settlements in 40 sampled blocks (7661084 to 7661172, 6 creators) came sorted.
- An escrow that is not settled by the end of the next epoch is pruned. Its whole amount is split between its hosts (minus the work coin burn, 0 by default) and the creator gets nothing back (`devshard_pruning.go`). With the mainnet epoch of about 23 h that leaves 23 to 46 h.

## Evidence
Testnet-3, `devshardctl` v6.1.0. The 4 nodes were switched from `f62b545aa` to `12bf27479` at height 82755, both escrows were opened before that.

| Escrow | Epoch | Settled by | Result |
|---|---|---|---|
| 82 | 229 | `devshardctl` | code 1, `host_stats slot_id 1 is not strictly increasing` |
| 82 | 229 | same settlement from `/v1/finalize`, slots sorted, `inferenced tx inference settle-devshard-escrow` | code 0 at 82877 |
| 83 | 230 | `devshardctl` | code 1, `host_stats slot_id 8 is not strictly increasing` |
| 83 | 230 | same settlement, slots sorted | code 0 at 82900 |

[Integration on `12bf27479`](https://github.com/gonka-ai/gonka/actions/runs/51300898445), tests that fail with this error. They stop in the new check of `inferenced tx inference settle-devshard-escrow`, before the tx is sent.

| Class | Test |
|---|---|
| AdditionalWorkCoinsTests | additional work coins burn at account settlement |
| WorkCoinsBurnTests | governance changes the burn for settlement and pruning |
| DevshardPostgresStorageTests | devshard sessions, diffs, signatures land in postgres |
| DevshardPostgresStorageTests | devshard pruning drops only the target epoch partition |
| DevshardVersiondSessionTests | devshard inference e2e with settlement via devshardd |
| DevshardVersiondSessionTests | devshard streaming inference e2e with settlement via devshardd |
| DevshardVersiondAdvancedTests | invalid inference is challenged via devshardd |

In the [run on `299cb9f81`](https://github.com/gonka-ai/gonka/actions/runs/51207645233), before the merge, the error does not appear. `devshard pruning drops only the target epoch partition` was already red there with another error, HTTP 502 `no devshard runtimes available for new inferences`.

## Root cause (code)
- `ValidateDevshardSettlementAccounting` (`inference-chain/x/inference/types/devshard_settlement_accounting.go:38`) checks the order for every version. It came with #2514, which says "Gateway-built payloads are already sorted". That is true for the new gateway, not for `devshardctl`. Before #2514 `TestVerifyDevshardSettlement_UnsortedHostStats` expected any order to pass.
- `buildSettlementJSON` (`devshard/cmd/devshardctl/main.go:895`) ranges over the `HostStats` map.

## Suggested fix
1. Chain: check the order only when `usesInferenceFees` is true (v7 and later). Released `devshardctl` then works without an update. Unit tests of `x/inference/types`, `keeper` and `module` pass with it once `TestVerifyDevshardSettlement_UnsortedHostStats` expects no error again. Not run on testnet-3.
```go
if usesInferenceFees && i > 0 && hs.SlotId <= prevSlot {
```
2. Or `devshardctl`: sort in `buildSettlementJSON`. Checked on testnet-3: `devshardctl` built from `12bf27479` with this line settled escrow 87, code 0 at 83295. The state root does not depend on the order.
```go
sort.Slice(stats, func(i, j int) bool { return stats[i].SlotID < stats[j].SlotID })
```
With only the second one everyone who runs `devshardctl` needs a new build before the upgrade, no released tag has the sort. `deploy/join/docker-compose.devshard-gateway.yml` still points to `mainnet-v0.2.15-v4-latest`, and that image runs `devshardctl`.

## Workaround
`settlement.json` is the answer of `POST /v1/finalize` (`/devshard/{id}/v1/finalize` with several escrows).
```
jq '.host_stats |= sort_by(.slot_id // 0)' settlement.json > sorted.json
inferenced tx inference settle-devshard-escrow sorted.json --from <creator> --node <rpc> --chain-id gonka-mainnet --gas 1000000 --gas-prices 1ngonka
```


</div>

---

## 💬 Comments (6)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/qdanik">@qdanik</a></span>
    <span class="issues-meta-item">commented 2026-12-23 13:49 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>We removed devshardctl in devshard/v7</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a></span>
    <span class="issues-meta-item">commented 2026-12-23 13:56 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@qdanik Right, in devshard/v7 it is gone. But it is still in upgrade-v0.2.18 and in the released v6.1.0.
After the upgrade the escrows of that devshardctl will not settle.
So only option 1 is needed, the check in the chain. devshardctl can stay as it is</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/qdanik">@qdanik</a></span>
    <span class="issues-meta-item">commented 2026-12-23 13:58 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <blockquote>
<p>@qdanik Right, in devshard/v7 it is gone. But it is still in upgrade-v0.2.18 and in the released v6.1.0.
After the upgrade the escrows of that devshardctl will not settle.
So only option 1 is needed, the check in the chain. devshardctl can stay as it is</p>
</blockquote>
<p>We don't built this module since v6</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a></span>
    <span class="issues-meta-item">commented 2026-12-23 14:01 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@qdanik Got it, then it does not block the release and the chain needs no fix.
In upgrade-v0.2.18 only the Integration tests still run through devshardctl, that is why 7 of them are red</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a></span>
    <span class="issues-meta-item">commented 2026-12-23 14:09 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I took the tests: #2573, one line in devshardctl, the chain is not touched.
@zxc0zxc0zxc nothing else is needed here</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a></span>
    <span class="issues-meta-item">commented 2026-12-23 14:36 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Fixed in #2573, <code>devshardctl</code> now writes the slots in order. The chain stays as it is</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2565](https://github.com/gonka-ai/gonka/issues/2565) every hour.
