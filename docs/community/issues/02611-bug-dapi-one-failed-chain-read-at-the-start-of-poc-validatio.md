---
title: "#2611 — [BUG] dapi: one failed chain read at the start of PoC validation costs a host every vote of the stage"
source: https://github.com/gonka-ai/gonka/issues/2611
issue_number: 2611
synced_at: 2026-12-29T21:20:04Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] dapi: one failed chain read at the start of PoC validation costs a host every vote of the stage
    <span class="issues-number">#2611</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/erkancamli">@erkancamli</a> opened 2026-12-27 19:32 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-27 19:32 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

A host casts no PoC validation votes for a whole stage when one block or one chain read fails at the moment validation starts. The API node starts validation on exactly one block height and reads everything it needs once, without a retry.

## Motivation

A participant passes only with valid votes above the threshold of the total network weight, so every silent validator raises the bar for the others. #2323 and #2340 describe votes that get lost after a job reached an ML node. Here the host never gets that far, and it loses all of its votes for the stage at once.

## Impact

- Who is affected: the host whose start failed does not vote, and the participants it was assigned to miss its votes.
- Is the effect network-wide or limited: one host and one PoC or confirmation PoC stage per failure.
- Likelihood: intermittent. It needs a failed read or a missed block at the start of the window. I found it by reading the code and reproduced it in tests and on a local network. I do not have mainnet logs that show it.
- Affected components: `decentralized-api`.

## Detailed description

On `upgrade-v0.2.18` (389060fb):

1. **The opening block.** `handlePhaseTransitions` starts validation when `blockHeight` equals the start of the window (`IsStartOfPoCValidationStage`, `ShouldStartValidation`). If that block is not processed, nothing starts the stage later. `ProcessNewBlock` skips a block when the node status or `EpochInfo` query fails, `handlePhaseTransitions` returns early when `UpdateNodeWithEpochData` fails, and the listener sees no blocks for at least 10 seconds after it loses the websocket.
2. **The reads before dispatch.** `GetBlockHash` for the PoC start block, then `Params`, `PocStageRecipe` and `AllPoCV2StoreCommitsForStage` in `ValidateAll` run once. When one of them fails, the function logs an error and returns.

The reconciliation that runs on later blocks brings the ML nodes into the validation state, so the host looks healthy, but it does not call `ValidateAll`.

To reproduce: make the status query fail for the block at `StartOfPoCValidation()` and process the next blocks normally. `ValidateAll` is never called. Or let `Params` fail once in `ValidateAll`: it returns and no participant is validated.

I also ran it on a local network: one validator built from this branch, the real API node, a mock ML node, and a proxy in front of the chain RPC that fails requests on command. The host had one commit to vote on in every stage.

| PoC stage | Fault | Votes on chain |
| --- | --- | ---: |
| 50 | none | 1 |
| 100 | none | 1 |
| 150 | all RPC requests fail for one block (about 2 seconds) at the start of the window | **0** |
| 200 | none | 1 |
| 250 | only the store commits query fails, for about 2 blocks | **0** |

I have a fix with tests and would like to open a PR.
</div>

---

> 🔄 **Auto-synced** from [Issue #2611](https://github.com/gonka-ai/gonka/issues/2611) every hour.
