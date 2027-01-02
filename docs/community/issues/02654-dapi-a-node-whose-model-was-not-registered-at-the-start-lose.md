---
title: "#2654 — dapi: a node whose model was not registered at the start loses its saved models, adding it again returns 500 and stops the config saves"
source: https://github.com/gonka-ai/gonka/issues/2654
issue_number: 2654
synced_at: 2027-01-02T15:29:51Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    dapi: a node whose model was not registered at the start loses its saved models, adding it again returns 500 and stops the config saves
    <span class="issues-number">#2654</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a> opened 2026-12-31 16:41 UTC</span>
    <span class="issues-meta-item">3 comments</span>
    <span class="issues-meta-item">Updated 2027-01-02 13:10 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span></div>
</div>

<div class="issues-content" markdown="1">
**Version:** `upgrade-v0.2.18` (`b4b5664de`), the same code is in `release/v0.2.17` and `main`. Reproduced on testnet-3 on 2026-12-31 with a QA build, the files named below are the same as in this commit.

## Summary
The API starts while the model of a saved node is not registered: the proposal has not passed yet, or the model was removed. The node is skipped, then two things go wrong:
- **The next save, within a minute, writes the node without models. After the model is approved a restart does not bring the node back.**
- **The host adds the node again and gets HTTP 500. The node works, but from then on every save of the config fails (nodes, heights, seeds) and the log shows no error.** After the next restart the node is gone if that first save is already done or the old model is still not registered.

## Observed (testnet-3)

| Time (UTC) | What happened |
|---|---|
| 10:19 | model removed, API restarted: `No valid models after filter`, 0 nodes loaded |
| 10:20 | `POST /admin/v1/nodes` with a registered model: **HTTP 500**, `UNIQUE constraint failed: inference_nodes.id (1555)`, the node works |
| 10:20 to 10:59 | `Executing flushToDB` 41 times, `Flushed dynamic config to DB` not once |
| 11:00 | API restarted: 0 nodes loaded |
| 11:04, PoC | 0 commits, 0 votes, the host is not in the next epoch |

The wiped models, a second run on two hosts:

| Time (UTC) | Without the fix | With the fix |
|---|---|---|
| 13:43 | model not registered, API restarted, saved models still there | the same |
| 13:45 | after the next save: saved models are `{}` | saved models still there |
| 13:51 | model registered again, API restarted: `at least one model must be specified`, node not loaded | node loaded |

## Cause
- `decentralized-api/broker/node_admin_commands.go:101`, `RegisterNode`: the model is deleted from the map of the saved config, `GetNodes` copies the list and not the maps.
- `internal/server/admin/node_handlers.go:232`: the node is appended to the saved list, which then holds the same id twice.
- `apiconfig/config_manager.go:1065`, `flushToDB`: `ReplaceInferenceNodes` runs first and fails on the second row, heights and seeds are not written. `StartAutoFlush` drops the error (`:1035`).

## Impact
One host, and only the node with that model. If it is the only node, the host has no weight for an epoch, about 23 h on mainnet, and casts no votes in the next two PoCs.

**Workaround:** send the same request once more. The second one returns 200 and saves work again.

## Suggested fix
1. In `RegisterNode` filter the models into a new map.
2. In `SetNodes` keep one entry per id, the last one.
3. Log the error in `StartAutoFlush`.

1 and 2 are tested, locally with the real handler, broker and database (3 of 3) and on testnet-3.

</div>

---

## 💬 Comments (3)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a></span>
    <span class="issues-meta-item">commented 2026-12-31 16:43 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian severity low, put on v0.3. Small change in the dapi node registration and config save, fits up-for-grabs.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/rsafarpour1991">@rsafarpour1991</a></span>
    <span class="issues-meta-item">commented 2027-01-01 07:06 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Hi, I’d like to take #2654 for v0.3 if it’s still available. I’d build on the reporter’s findings by filtering models without mutating the saved config, keeping one entry per node ID on re-registration, and logging auto-flush errors. I’d add a regression test covering restart, re-registration and persistence after the first request.</p>
<p>My proposed fixed reward is <strong>US$350 equivalent</strong>, with an estimate of <strong>1–2 working days</strong> after scope confirmation. Would the team support this under the contributor rewards program? I understand payouts require governance approval. Could you confirm availability and whether a developer based in Iran is eligible to participate and receive USDT under the program’s rules? I’ll wait for confirmation before starting.</p>
<p>Thanks, Reza</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/starikan123">@starikan123</a></span>
    <span class="issues-meta-item">commented 2027-01-02 13:10 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I have a fix for this one with tests: #2665.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2654](https://github.com/gonka-ai/gonka/issues/2654) every hour.
