---
title: "#2556 — [BUG] ML node: the watcher blocks its event loop for 35 s on a vLLM failure, and a stopped load can end the next one"
source: https://github.com/gonka-ai/gonka/issues/2556
issue_number: 2556
synced_at: 2026-12-23T23:14:05Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] ML node: the watcher blocks its event loop for 35 s on a vLLM failure, and a stopped load can end the next one
    <span class="issues-number">#2556</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-22 19:37 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-22 19:37 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary
When vLLM dies, the ML node's watcher blocks its own event loop for 35 seconds before the process exits. When a model load is stopped and replaced by another one, the error of the stopped load can end the ML node process during the new load.

## Impact
- Affected: any host whose vLLM crashes, and any host whose deployment changes while a model is still loading.
- Likelihood: the first case happens at every restart the watcher makes. How often a load is replaced during its start in production was not measured.
- Component: `mlnode/packages/api`.

## Detailed description
**Blocked event loop.** After three failed health checks `watch_managers` calls `manager.stop()` on the event loop. `InferenceManager._stop` schedules the shutdown on that same loop and then waits up to 35 seconds for it, so the shutdown cannot run until the wait is over, and the process then exits without it. The ML node API answers nothing during that time. If `stop()` raises, the watcher task ends and the process does not exit.

To reproduce, kill the vLLM process of a serving ML node. On one RTX A6000 with Qwen2.5-7B-Instruct the ML node process exited about 40 seconds after the kill.

**Error of a stopped load.** The thread of a load wakes up to 3 seconds after `/stop`, finds its vLLM gone and marks the manager as failed. By then the manager can already belong to the next load. The watcher sees a failed manager three times and ends the process.

To reproduce, send `POST /api/v1/inference/up`, then `POST /api/v1/stop` while the model is loading, then `POST /api/v1/inference/up` again. In both of two runs the process exited during the second load, 42 to 45 seconds after the stop.

</div>

---

> 🔄 **Auto-synced** from [Issue #2556](https://github.com/gonka-ai/gonka/issues/2556) every hour.
