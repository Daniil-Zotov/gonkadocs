---
title: "#2637 — [BUG] ML node: starting a model download pauses every inference stream and /health until Hugging Face answers"
source: https://github.com/gonka-ai/gonka/issues/2637
issue_number: 2637
synced_at: 2026-12-31T15:27:53Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] ML node: starting a model download pauses every inference stream and /health until Hugging Face answers
    <span class="issues-number">#2637</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/gulldan">@gulldan</a> opened 2026-12-29 16:03 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-29 16:03 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

While `POST /api/v1/models/download` waits for Hugging Face, the ML node's event loop is blocked: no inference stream gets a token, and neither `/health` nor `/api/v1/state` answers. `ModelManager` makes the request on the loop that also proxies the streams.

## Motivation

The API node starts model downloads on a node that serves inference (`isInDownloadWindow` in `mlnode_background_manager.go`, `ensureDeploymentReady` in `broker/node_worker_commands.go`), so the pause can fall on live requests.

## Impact

- Who is affected: hosts whose serving ML node starts a model download, and developers whose requests are on it.
- Is the effect network-wide or limited: limited to that ML node.
- Likelihood: edge case. It needs a configured model that is not fully in the node's cache. The pause lasts as long as the Hugging Face request: about 0.3 s from my connection, longer on a slow route. `list_repo_files` in the pinned `huggingface-hub` 0.36.0 sends its first request without a timeout.
- Affected components: ML node API (`api/models`). Over 5 s the pause can also fail the API node's status check, which marks the node `FAILED` until the broker sees it healthy again.

## Detailed description

Blocking calls on the event loop in `mlnode/packages/api/src/api/models`:

- `add_model` calls `is_model_exist`, which calls `list_repo_files`
- `_download_model` calls `_verify_download_success`, which makes the same request
- `delete_model` calls `scan_cache_dir` and `strategy.execute()`
- `_monitor_download_progress` calls `scan_cache_dir` every 60 s
- `GET /api/v1/models/space` calls `scan_cache_dir`
- `DownloadTask._terminate_process_tree` calls `psutil.wait_procs`, for up to 5 s

To reproduce: start a streamed request on a serving node, then send `POST /api/v1/models/download` for a model that is not in its cache, over a slow route to Hugging Face.

Measured on `upgrade-v0.2.18` at `b4b5664` with the node's own `api.proxy` and `api.models`: 30 concurrent streams at 30 tokens/s, one download request during the streams. vLLM and Hugging Face were local stand-ins, the second with a set delay.

| Hugging Face answers after | Longest pause in a stream | `/health` probes that took over 5 s |
|---|---|---|
| 0.3 s | 0.34 s | 0 of 5 |
| 2 s | 2.05 s | 0 of 5 |
| 8 s | 8.08 s | 1 of 6 |

One run per row, `/health` on port 5000 probed once a second. All streams completed: tokens arrived late, none were lost. I did not run this on a full ML node image or with a real API node. From the code, one pause should not restart vLLM, because `InferenceUpNodeCommand` checks the node again before it stops it.

</div>

---

> 🔄 **Auto-synced** from [Issue #2637](https://github.com/gonka-ai/gonka/issues/2637) every hour.
