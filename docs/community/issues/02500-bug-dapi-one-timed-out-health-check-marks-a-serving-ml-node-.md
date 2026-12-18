---
title: "#2500 — [BUG] dapi: one timed-out health check marks a serving ML node FAILED and restarts it"
source: https://github.com/gonka-ai/gonka/issues/2500
issue_number: 2500
synced_at: 2026-12-18T22:53:10Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] dapi: one timed-out health check marks a serving ML node FAILED and restarts it
    <span class="issues-number">#2500</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/yaUrich">@yaUrich</a> opened 2026-12-18 12:52 UTC</span>
    <span class="issues-meta-item">3 comments</span>
    <span class="issues-meta-item">Updated 2026-12-18 19:39 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

While an ML node is in `INFERENCE`, the participant API checks its inference health with a 5 s timeout. One failed check sets the node to `FAILED`, with no retry ([`broker.go` L971](https://github.com/gonka-ai/gonka/blob/f808d831f2d44520f74a4952d7790f5ae259850a/decentralized-api/broker/broker.go#L971), [L1694–L1701](https://github.com/gonka-ai/gonka/blob/f808d831f2d44520f74a4952d7790f5ae259850a/decentralized-api/broker/broker.go#L1694-L1701) at `release/v0.2.17`). The API then stops vLLM and starts it again. A node that is serving requests stops serving for about 5 to 10 minutes.

## Motivation

One missed request is a weak signal for a node that answers the same API's other requests in the same second. Each false restart takes the node's capacity away for minutes, and clients get errors. The same idea on the ML node side, unhealthy only after 3 consecutive failures, was proposed in #1421 and closed without merge.

## Impact

- Who is affected: hosts, and developers whose requests land on the node during the restart.
- Is the effect network-wide or limited: limited to the ML node whose health request failed, but it can hit any node.
- Likelihood: intermittent. On Community DevNet, 5 cases in 3 days on one node, 12 failed checks.
- Affected components: dapi broker (`queryNodeStatus`, `InferenceHealth`), the ML node stop and start path.

## Detailed description

Setup: Community DevNet, participant API `0.2.15-post3` on node2, its ML node on node13 (`Qwen/Qwen3-4B-Thinking-2507`, `ghcr.io/gonka-ai/mlnode:4.0.0-sigma3`), constant load of 1 to 3 rps. The same check, with the same timeout and no retry, is in `release/v0.2.17`, `upgrade-v0.2.18`, `upgrade-v0.2.18-sdk` and `main` (18.12.2026).

| First failed check, UTC | Failed checks | Stop and start cycles | Check passes again | vLLM at the first failure |
|---|---|---|---|---|
| 2026-12-11 09:20:48 | 2 | 2 | 09:25:43 | 6 running, 0 waiting, KV cache 11 % |
| 2026-12-12 04:50:48 | 2 | 2 | 04:55:43 | 1 to 5 running, 0 waiting, KV cache 9 % or less |
| 2026-12-12 11:05:48 | 4 | 4 | 11:15:43 | 19 running, 0 waiting, KV cache 29 % |
| 2026-12-12 16:23:48 | 2 | 2 | 16:29:43 | 6 running, 0 waiting, KV cache 9 % |
| 2026-12-13 02:26:48 | 2 | 2 | 02:31:43 | 3 to 4 running, 0 waiting, KV cache 5 to 7 % |

Observed:

- Each failure is one `/health` request with no answer in 5 s. About 24 s later the API stops vLLM and starts it again.
- None of the 12 failed requests reached the ML node: the ML node proxy and the ML node have no log entry for them. In the same second, `/state` and `/pow/status` from the same API to the same node answered within milliseconds.
- After a restart the check failed again while vLLM was almost idle: 0 to 2 running, KV cache 2 % or less.
- 2026-12-12 04:53 to 04:55, clients of two gateways got 76 errors on this model (503 and 502).

Not established: why the health request does not reach the ML node. In two cases the API logged 19 and 83 transport errors to this node.

Expected from the code, not run as a separate test: delaying one `/health` answer of a serving ML node beyond 5 s is enough for a restart.

Possible fixes: mark the node `FAILED` only after several consecutive failed checks, or do not restart a node that has completed inference requests since the previous check.

Details: paranjko/external-test-lab#398.

</div>

---

## 💬 Comments (3)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/zpoken">@zpoken</a></span>
    <span class="issues-meta-item">commented 2026-12-18 13:04 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian, is it worth picking up? </p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tcharchian">@tcharchian</a></span>
    <span class="issues-meta-item">commented 2026-12-18 19:18 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@yaUrich what the severity is?</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/qdanik">@qdanik</a></span>
    <span class="issues-meta-item">commented 2026-12-18 19:39 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>But why this health check has failed?
Do we see a reason in dapi logs?</p>
<p>Please, collect logs from the involved containers and share it here  </p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2500](https://github.com/gonka-ai/gonka/issues/2500) every hour.
