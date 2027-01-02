---
title: "#2645 — [BUG] ML node: /stop answers OK while some vLLM instances are still running"
source: https://github.com/gonka-ai/gonka/issues/2645
issue_number: 2645
synced_at: 2027-01-02T07:51:11Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] ML node: /stop answers OK while some vLLM instances are still running
    <span class="issues-number">#2645</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/hotandcold109-glitch">@hotandcold109-glitch</a> opened 2026-12-31 00:00 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-31 00:00 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary
`VLLMRunner.stop()` stops the vLLM instances one after another: it sends SIGINT to one instance, waits up to 20 seconds for it, and only then signals the next one. `InferenceManager._async_stop()` waits 35 seconds for the whole `stop()`, then drops the runner, and `POST /api/v1/stop` answers `{"status": "OK"}`. With several instances the stop can take longer than that, so the node reports a finished stop while some instances are still running.

## Motivation
Several instances per node is a published configuration. On `upgrade-v0.2.18`, `deploy/join/node-configs/node-config-deepseekv4flash0731-B300.json` sets `--tensor-parallel-size 1`, so a server with 8 GPUs runs 8 instances. The B200 and H200 configs of the same model use 2 GPUs per instance, so 8 GPUs run 4.

## Impact
- Who is affected: hosts whose ML node runs more than one vLLM instance.
- Is the effect network-wide or limited: limited to the node being stopped or redeployed.
- Likelihood: `/stop` answers too early when 8 instances need more than 4.4 seconds each to exit, or when two instances hang (20 seconds each).
- New instances start 5 seconds apart, so an old and a new instance share a GPU and a port only when exits are slower: over 8.75 seconds each with 8 instances, or about three hung ones.
- Affected components: `mlnode/packages/api` (`inference/vllm/runner.py`, `inference/manager.py`).

## Detailed description
1. The API node changes a deployment with `client.Stop(ctx)` and then `client.InferenceUp(...)` (`decentralized-api/broker/node_worker_commands.go`), without checking that the old processes are gone.
2. `_async_stop()` runs `vllm_runner.stop` in an executor under `asyncio.wait_for(..., timeout=35.0)`. On timeout it sets `self.vllm_runner = None` and the state to `STOPPED`, while the executor thread keeps stopping the remaining instances.
3. `/inference/up` is accepted, because there is no runner any more, and starts new instances on the same GPUs and ports (5001, 5002, ...).

To check a node: look for `vllm_runner.stop() timed out after 10 seconds.` in the ML node log (the text says 10, the limit is 35).

To reproduce the timing without a GPU, run `stop()` over 8 fake instances on a manual clock:

| 8 instances | Now | Signalled together |
| --- | --- | --- |
| exit 5 s after SIGINT | 40 s | 5 s |
| ignore SIGINT | 160 s | 20 s |

Eight real processes on Linux (small Python scripts, not vLLM) give the same: 40.3 s and 160.2 s now, 5.1 s and 20.1 s when signalled together.

I have not measured how long a real vLLM instance takes to exit and have not reproduced this on a GPU host.

Related: #2556 and #2557 are about the watcher that blocks on the same 35 second limit. They do not change `VLLMRunner.stop()`.

</div>

---

> 🔄 **Auto-synced** from [Issue #2645](https://github.com/gonka-ai/gonka/issues/2645) every hour.
