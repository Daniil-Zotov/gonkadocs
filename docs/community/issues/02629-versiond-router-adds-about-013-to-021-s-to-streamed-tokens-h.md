---
title: "#2629 — versiond-router adds about 0.13 to 0.21 s to streamed tokens (HAProxy waits for full packets)"
source: https://github.com/gonka-ai/gonka/issues/2629
issue_number: 2629
synced_at: 2026-12-30T17:46:37Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-closed"><svg viewBox="0 0 16 16"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"/></svg></span>
    versiond-router adds about 0.13 to 0.21 s to streamed tokens (HAProxy waits for full packets)
    <span class="issues-number">#2629</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Closed</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-29 08:05 UTC</span>
    <span class="issues-meta-item">2 comments</span>
    <span class="issues-meta-item">Updated 2026-12-29 17:20 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">

## Summary

An answer streamed through `versiond-router` reaches the client 130 to 210 ms (p50) after the ML node sent it, and the first token is 120 to 214 ms late. Adding `option http-no-delay` to the router's HAProxy config brings the first-token delay down to 1.3 to 1.8 ms. This was the largest delay we found on the way from the ML node back to the client.

## Motivation

Every streamed chat answer goes through this hop, and we saw the delay at every load level and prompt size we measured. It also hides smaller delays behind it.

## Impact

- Affected components: `versiond-router`
- Who is impacted (developers, hosts): developers who stream answers; hosts, who run the router
- Which metric is expected to improve and how much: time to first token by about 0.12 to 0.21 s at p50 in our setup

## Detailed description

Delay from the ML node's nginx sending a token to the client receiving it, so the model's own time is not included:

| router config | concurrent requests | first token, p50 / p99 | every token, p50 / p99 |
| --- | --- | --- | --- |
| as shipped | every measured level, 1 to 512 | 120 to 214 ms (range of p50) | 130 to 210 ms (range of p50) |
| `option http-no-delay` | 1 | 1.8 / 6.1 ms | 1.8 / 88 ms |
| `option http-no-delay` | 64 | 1.3 / 7.7 ms | 2.3 / 438 ms |

Two other holds were still active in the runs with the option on, one in the ML node's nginx and one in the chat frame sink. Each has its own issue. We think they cause the high p99 values that remain, but we did not separate them here.

Setup: `devshard/v7` at eca316c49, the `local-test-net` compose stack on one GPU server (one 48 GB GPU, 12 vCPU), two participants with their own proxy, router, versiond, Postgres and ML node, one gateway, one escrow. The model was Qwen2.5-7B-Instruct-AWQ on vLLM 0.25.1. Load limits in the stack were opened for the test. Times come from packet captures.

Where in the code: `versiond-router/haproxy.cfg.template:49`, the `defaults` section, sets no `http-no-delay`. The file is identical on `main`, `upgrade-v0.2.18` and `devshard/v7`.

Likely cause, not proven: the HAProxy manual says that without this option HAProxy lets the system wait for enough data to send full packets, and that interactive traffic then sees "typical delays [...] around 200 ms per round trip" ([HAProxy 3.2, `option http-no-delay`](https://docs.haproxy.org/3.2/configuration.html)). That fits the numbers, but we did not confirm it in a packet capture. The effect of the option itself is measured.

To reproduce:

1. Start the `local-test-net` stack with a real model and a gateway, and send streamed chat requests one at a time.
2. Capture packets at the ML node's nginx and at the client, and compare the send and receive time of each token.
3. Add `option http-no-delay` under `defaults` in `/etc/haproxy/haproxy.cfg.template` in each router container, restart the routers and repeat.

## Expected outcome

- The router forwards each streamed event when it arrives; the added delay at p50 is a few milliseconds.
- No protocol or configuration change for hosts apart from the new router image. Backward compatible.

## Proposed approach

- Add `option http-no-delay` to the `defaults` section. This is the change we measured.
- Alternative: set it only on the backends that serve chat, so that other traffic keeps full packets. HAProxy accepts the option in a backend. We did not measure this variant.
- The HAProxy manual warns that the option raises bandwidth and CPU use and may lower performance on high-latency links, and says not to use it by default. We did not measure router CPU, bytes on the wire or a high-latency link, so the pull request should include those.
- Also not measured: TLS, more than two participants, and streams from devshard versions before v7.
- Suggested base branch: `upgrade-v0.2.18`, because hosts get a new router image with that release and the last router change (#2564) went there.

</div>

---

## 💬 Comments (2)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/kaileido">@kaileido</a></span>
    <span class="issues-meta-item">commented 2026-12-29 08:05 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I'm working on this and will open a pull request with before and after measurements on real containers.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/kaileido">@kaileido</a></span>
    <span class="issues-meta-item">commented 2026-12-29 17:20 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Closing: this overstated the production impact. The delay appears only on HTTP/1.1 streams, while the approved gateway versions (v6, v6.1) use peer RPC over HTTP/2 by default, which HAProxy does not hold. Only the HTTP/1.1 fallback is affected, how often it happens was not measured, and the option costs extra packets and proxy CPU. Details in #2639.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2629](https://github.com/gonka-ai/gonka/issues/2629) every hour.
