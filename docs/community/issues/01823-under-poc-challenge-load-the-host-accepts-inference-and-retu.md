---
title: "#1823 — Under PoC challenge load the host accepts inference and returns an empty stream instead of rejecting it"
source: https://github.com/gonka-ai/gonka/issues/1823
issue_number: 1823
synced_at: 2026-12-22T09:09:25Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Under PoC challenge load the host accepts inference and returns an empty stream instead of rejecting it
    <span class="issues-number">#1823</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/tcharchian">@tcharchian</a> opened 2026-09-23 01:05 UTC</span>
    <span class="issues-meta-item">3 comments</span>
    <span class="issues-meta-item">Updated 2026-12-21 23:37 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
During the long-running PoC test #1811 by @maria-mitina, a host under challenge load stayed responsive to inference: it confirmed a receipt (`has_receipt=true` on `race_completed`) and then returned an empty stream. The attempt never won the race. Other hosts won with real content, so clients still received answers. The expected behavior is that a host under challenge load rejects the inference and does not take the receipt.

</div>

---

## 💬 Comments (3)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/akup">@akup</a></span>
    <span class="issues-meta-item">commented 2026-10-12 20:53 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@qdanik But why gateway at all sends inferences to PoC challenged hosts?</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/yaUrich">@yaUrich</a></span>
    <span class="issues-meta-item">commented 2026-12-18 13:25 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Same outcome on Community DevNet during regular PoC. The host takes the receipt, gets no free ML node and closes an empty stream. Host <code>devshard/v6.1.0-rc3</code>, gateway <code>v6.1.0-rc3</code>, chain <code>v0.2.17</code>, model <code>Qwen/Qwen3-8B</code>. During PoC the only 8B ML node still serving was one of the two ML nodes of node8.</p>
<p>Observed:
- 2026-12-16 15:45–21:44 UTC: node8 left 7517 requests unfinished after <code>no nodes available ... ResourceExhausted</code>. The gateway recorded 7540 empty streams from node8, about 20 s each.
- PoC of epoch 618, blocks 909409–909469, 2026-12-17 07:42–07:48 UTC: node8 got 2582 of 2638 8B attempts. 1368 ended <code>acquire_err</code> / <code>execution_no_finish</code> on the host and <code>empty_stream</code> on the gateway. Receipt in about 19 ms, stream closed after 20.0 s (p50).
- In that PoC 406 of 1679 client 8B requests failed before the first byte.
- Escrows 15354 and 15362 settled at block 909829 with 1193 and 382 node8 slot misses. The host log has the same counts of unfinished node8 requests in them.</p>
<p>Code, tag <code>devshard/v6.1.0</code> (same in <code>main</code>; <code>devshard/v7</code> keeps the same order):
- No ML node check runs before the receipt. The gate there covers only <code>ErrRequestsDisabled</code> (<a href="https://github.com/gonka-ai/gonka/blob/f12526a671d838ea4c349accdaf7192caba78637/devshard/host/host.go#L668-L681">host.go#L668-L681</a>, receipt at <a href="https://github.com/gonka-ai/gonka/blob/f12526a671d838ea4c349accdaf7192caba78637/devshard/host/host.go#L714-L715">#L714-L715</a>).
- The ML node is acquired later, in 10 attempts 2 s apart. The comment there ties this limit to an epoch phase change (<a href="https://github.com/gonka-ai/gonka/blob/f12526a671d838ea4c349accdaf7192caba78637/devshard/cmd/devshardd/inference/engine.go#L27-L31">engine.go#L27-L31</a>, <a href="https://github.com/gonka-ai/gonka/blob/f12526a671d838ea4c349accdaf7192caba78637/devshard/cmd/devshardd/inference/engine.go#L198-L226">#L198-L226</a>).
- <code>ErrRequestsDisabled</code> already maps to a no-receipt 503 with <code>X-Devshard-Error</code> (<a href="https://github.com/gonka-ai/gonka/blob/f12526a671d838ea4c349accdaf7192caba78637/devshard/transport/inference.go#L98-L103">inference.go#L98-L103</a>).</p>
<p>Suggestions:
- Reserve the ML node before <code>signReceipt</code>. With none free, return a no-receipt 503 with its own <code>X-Devshard-Error</code> code. The nonce then ends as a refusal, not an execution timeout.
- <code>host-health.md</code> quarantines a host for 60 min on 503 (<a href="https://github.com/gonka-ai/gonka/blob/f12526a671d838ea4c349accdaf7192caba78637/devshard/docs/host-health.md#L21">#L21</a>). This refusal needs an exemption: with one serving host, a quarantine removes the model for an hour.</p>
<h1>2107 reports the same host outcome, <code>acquire_err</code> after the receipt, during confirmation PoC.</h1>
<p>Details: paranjko/external-test-lab#414, paranjko/external-test-lab#410</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/qdanik">@qdanik</a></span>
    <span class="issues-meta-item">commented 2026-12-21 23:37 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@yaUrich https://github.com/gonka-ai/gonka/pull/2538 - please, test it  </p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #1823](https://github.com/gonka-ai/gonka/issues/1823) every hour.
