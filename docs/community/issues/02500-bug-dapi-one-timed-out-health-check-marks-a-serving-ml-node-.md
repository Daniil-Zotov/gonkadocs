---
title: "#2500 — [BUG] dapi: one timed-out health check marks a serving ML node FAILED and restarts it"
source: https://github.com/gonka-ai/gonka/issues/2500
issue_number: 2500
synced_at: 2026-12-23T02:35:04Z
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
    <span class="issues-meta-item">6 comments</span>
    <span class="issues-meta-item">Updated 2026-12-22 17:25 UTC</span>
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

## 💬 Comments (6)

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
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/yaUrich">@yaUrich</a></span>
    <span class="issues-meta-item">commented 2026-12-19 09:22 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p><strong>Severity:</strong> medium. Each case takes one serving ML node out for 5 to 10 minutes, and requests routed to it fail meanwhile. The chain, consensus and funds are not affected. It repeats after the upgrade: a sixth case came on 2026-12-19 with participant API v0.2.17 and <code>mlnode:4.0.0-sigma5</code>.</p>
<p><strong>Why the check failed:</strong> not found yet. The API log gives no reason beyond the timeout: <code>Get "http://&lt;ml-node-host&gt;:5000/v3.0.8/health": context deadline exceeded</code>. The logs of the API, nginx in front of the ML node and the ML node show where the request is lost:</p>
<ul>
<li>The failed <code>/health</code> requests never reach nginx on the ML node host: no access-log entry, not even 499 (<code>proxy_ignore_client_abort</code> is off). In the same second the same nginx logs <code>/state</code> and <code>/pow/status</code> from the same API host, port 8080, answered in milliseconds.</li>
<li>vLLM is up when the first check fails: its local <code>/health</code> answers every 2 s, and inference requests from the API keep completing.</li>
<li>The 01:28:38 check came while vLLM was starting. nginx would have answered 502 at once, as it did at 01:31:38, but the request did not reach it.</li>
<li>Between vLLM's start at 01:29:19 and the 01:30:28 check, no inference request from the API reached vLLM, and at 01:30:28 the API logged <code>transport error</code> for inference requests to this node as well.</li>
</ul>
<p>So requests from the API's HTTP client to port 5000 of the ML node host are lost before nginx, while port 8080 works. The five cases in the issue description show the same: none of their 12 failed requests is in the nginx or ML node logs.</p>
<p>The timeouts come only where the API reaches its ML node on another server:</p>
<ul>
<li>The same API also serves an ML node on its own host. That node had no health check timeout in the API logs we have, 2026-12-10 to 2026-12-13 and since 2026-12-18.</li>
<li>Six other participant APIs, each with its ML node on the same host, have had none either. Their logs start between 2026-12-11 and 2026-12-18.</li>
<li>The one other pair on our stand where the API and the ML node are on different servers has none in its log, but that log starts only on 2026-12-18.</li>
</ul>
<p>2026-12-19, UTC:</p>
<table>
<thead>
<tr>
<th>Check sent</th>
<th>Result</th>
<th>In nginx</th>
<th>Then</th>
</tr>
</thead>
<tbody>
<tr>
<td>01:26:38</td>
<td>timeout</td>
<td>no</td>
<td><code>FAILED</code>; vLLM stopped at 01:27:33, up at 01:29:19</td>
</tr>
<tr>
<td>01:28:38</td>
<td>timeout</td>
<td>no</td>
<td>still <code>FAILED</code>, vLLM starting</td>
</tr>
<tr>
<td>01:30:28</td>
<td>timeout</td>
<td>no</td>
<td><code>FAILED</code>; vLLM stopped at 01:31:08, up at 01:31:43</td>
</tr>
<tr>
<td>01:31:38</td>
<td>502</td>
<td>yes</td>
<td>vLLM was down</td>
</tr>
<tr>
<td>01:33:38</td>
<td>200</td>
<td>yes</td>
<td><code>INFERENCE</code></td>
</tr>
</tbody>
</table>
<details><summary>API, lines for this ML node (addresses replaced)</summary>


<pre><code>01:24:38 INFO queryNodeStatus. Queried node status currentStatus=INFERENCE prevStatus=INFERENCE
01:25:38 INFO queryNodeStatus. Queried node status currentStatus=INFERENCE prevStatus=INFERENCE
01:26:38 INFO queryNodeStatus. Queried node status currentStatus=INFERENCE prevStatus=INFERENCE
01:26:43 INFO queryNodeStatus. Node inference health check failed currentStatus=FAILED prevStatus=INFERENCE err=&quot;Get \&quot;http://&lt;ml-node-host&gt;:5000/v3.0.8/health\&quot;: context deadline exceeded&quot;
01:27:03 INFO Dispatching reconciliation command target_status=INFERENCE target_poc_status=IDLE blockHeight=936849
01:27:34 INFO Sending inference/up request to node inferenceUpUrl=http://&lt;ml-node-host&gt;:8080/v3.0.8/api/v1/inference/up
01:28:38 INFO queryNodeStatus. Queried node status currentStatus=INFERENCE prevStatus=FAILED
01:28:43 INFO queryNodeStatus. Node inference health check failed currentStatus=FAILED prevStatus=FAILED err=&quot;Get \&quot;http://&lt;ml-node-host&gt;:5000/v3.0.8/health\&quot;: context deadline exceeded&quot;
01:29:19 INFO Successfully brought up inference on node
01:30:28 INFO queryNodeStatus. Queried node status currentStatus=INFERENCE prevStatus=INFERENCE
01:30:33 INFO queryNodeStatus. Node inference health check failed currentStatus=FAILED prevStatus=INFERENCE err=&quot;Get \&quot;http://&lt;ml-node-host&gt;:5000/v3.0.8/health\&quot;: context deadline exceeded&quot;
01:30:38 INFO Dispatching reconciliation command target_status=INFERENCE target_poc_status=IDLE blockHeight=936888
01:31:10 INFO Sending inference/up request to node inferenceUpUrl=http://&lt;ml-node-host&gt;:8080/v3.0.8/api/v1/inference/up
01:31:38 INFO queryNodeStatus. Queried node status currentStatus=INFERENCE prevStatus=FAILED
01:31:38 INFO queryNodeStatus. Node inference health check failed currentStatus=FAILED prevStatus=FAILED err=&quot;unexpected status code: 502&quot;
01:31:43 INFO Successfully brought up inference on node
01:33:38 INFO queryNodeStatus. Queried node status currentStatus=INFERENCE prevStatus=INFERENCE
</code></pre>


From 01:30:28 to 01:30:53 the API also logged 25 lines `ERROR Node failed ... reason="transport error"` for this node, six of them at 01:30:28.

</details>

<details><summary>nginx in front of the ML node, requests from the API host</summary>


<pre><code>01:24:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/state HTTP/1.1&quot; 200 168
01:24:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/inference/pow/status HTTP/1.1&quot; 200 87
01:24:38 &lt;api-host&gt; &quot;GET /v3.0.8/health HTTP/1.1&quot; 200 5
01:25:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/state HTTP/1.1&quot; 200 168
01:25:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/inference/pow/status HTTP/1.1&quot; 200 87
01:25:38 &lt;api-host&gt; &quot;GET /v3.0.8/health HTTP/1.1&quot; 200 5
01:26:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/state HTTP/1.1&quot; 200 168
01:26:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/inference/pow/status HTTP/1.1&quot; 200 87
01:28:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/state HTTP/1.1&quot; 200 152
01:28:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/inference/pow/status HTTP/1.1&quot; 200 38
01:30:28 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/state HTTP/1.1&quot; 200 168
01:30:28 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/inference/pow/status HTTP/1.1&quot; 200 87
01:30:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/state HTTP/1.1&quot; 200 168
01:31:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/state HTTP/1.1&quot; 200 152
01:31:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/inference/pow/status HTTP/1.1&quot; 200 38
2026/12/19 01:31:38 [error] 29#29: *3145172 connect() failed (111: Connection refused) while connecting to upstream, client: &lt;api-host&gt;, server: , request: &quot;GET /v3.0.8/health HTTP/1.1&quot;
01:31:38 &lt;api-host&gt; &quot;GET /v3.0.8/health HTTP/1.1&quot; 502 157
01:33:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/state HTTP/1.1&quot; 200 168
01:33:38 &lt;api-host&gt; &quot;GET /v3.0.8/api/v1/inference/pow/status HTTP/1.1&quot; 200 87
01:33:38 &lt;api-host&gt; &quot;GET /v3.0.8/health HTTP/1.1&quot; 200 5
</code></pre>


</details>

<details><summary>ML node: vLLM and its manager</summary>


<pre><code>01:24:38 vllm &lt;api-host&gt;:0 - &quot;GET /health HTTP/1.1&quot; 200 OK
01:25:38 vllm &lt;api-host&gt;:0 - &quot;GET /health HTTP/1.1&quot; 200 OK
01:26:35 vllm 127.0.0.1:43634 - &quot;GET /health HTTP/1.1&quot; 200 OK
01:26:35 vllm &lt;api-host&gt;:0 - &quot;POST /v1/chat/completions HTTP/1.1&quot; 200 OK
01:26:36 vllm &lt;api-host&gt;:0 - &quot;POST /v1/chat/completions HTTP/1.1&quot; 200 OK
01:26:36 vllm &lt;api-host&gt;:0 - &quot;POST /v1/chat/completions HTTP/1.1&quot; 200 OK
01:26:37 vllm 127.0.0.1:60786 - &quot;GET /health HTTP/1.1&quot; 200 OK
01:26:39 vllm &lt;api-host&gt;:0 - &quot;POST /v1/chat/completions HTTP/1.1&quot; 200 OK
01:26:39 vllm 127.0.0.1:60786 - &quot;GET /health HTTP/1.1&quot; 200 OK
01:26:41 vllm &lt;api-host&gt;:0 - &quot;POST /v1/chat/completions HTTP/1.1&quot; 200 OK
01:26:41 vllm 127.0.0.1:60786 - &quot;GET /health HTTP/1.1&quot; 200 OK
01:26:43 vllm 127.0.0.1:60786 - &quot;GET /health HTTP/1.1&quot; 200 OK
01:26:45 vllm &lt;api-host&gt;:0 - &quot;POST /v1/chat/completions HTTP/1.1&quot; 200 OK
01:26:45 vllm 127.0.0.1:60786 - &quot;GET /health HTTP/1.1&quot; 200 OK
01:26:45 vllm &lt;api-host&gt;:0 - &quot;POST /v1/chat/completions HTTP/1.1&quot; 200 OK
01:27:33 api.inference.manager - INFO - Starting vLLM service shutdown...
01:29:19 manager &lt;nginx&gt; - &quot;POST /api/v1/inference/up HTTP/1.1&quot; 200 OK
01:31:08 api.inference.manager - INFO - Starting vLLM service shutdown...
01:31:43 manager &lt;nginx&gt; - &quot;POST /api/v1/inference/up HTTP/1.1&quot; 200 OK
01:33:38 vllm &lt;api-host&gt;:0 - &quot;GET /health HTTP/1.1&quot; 200 OK
</code></pre>


`127.0.0.1` is the ML node's own check of vLLM.

</details>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/yaUrich">@yaUrich</a></span>
    <span class="issues-meta-item">commented 2026-12-19 13:23 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@qdanik In short: most likely a network problem between the two hosts. The failed checks never reach the ML node, and the timeouts come only where the API and its ML node are on different servers.</p>
<p>The network is outside dapi, but dapi can absorb it. We don't know how often such short drops happen between hosts on mainnet, and today one lost request takes a serving ML node out for 5 to 10 minutes.</p>
<p>Proposal: mark the node FAILED only after several failed health checks in a row (for example 3), or keep it in INFERENCE while it has served inference requests since the previous check.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/chenyiheng162-byte">@chenyiheng162-byte</a></span>
    <span class="issues-meta-item">commented 2026-12-22 17:25 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I'd like to take this. I have a fix with a regression test against upgrade-v0.2.18: a serving node is marked FAILED only after several consecutive failed health checks. I will open a PR.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2500](https://github.com/gonka-ai/gonka/issues/2500) every hour.
