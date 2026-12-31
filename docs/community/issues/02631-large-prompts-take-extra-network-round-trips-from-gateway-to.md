---
title: "#2631 — Large prompts take extra network round trips from gateway to host because TCP slow start restarts on idle connections"
source: https://github.com/gonka-ai/gonka/issues/2631
issue_number: 2631
synced_at: 2026-12-31T15:27:57Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Large prompts take extra network round trips from gateway to host because TCP slow start restarts on idle connections
    <span class="issues-number">#2631</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-29 08:05 UTC</span>
    <span class="issues-meta-item">1 comment</span>
    <span class="issues-meta-item">Updated 2026-12-29 08:05 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">

## Summary

When a gateway sends a large prompt over a connection that has been idle, Linux shrinks the TCP congestion window again, so the upload needs several more round trips. With a 50 ms round trip between gateway and host, turning this off (`net.ipv4.tcp_slow_start_after_idle=0`) cut the time for a 100k-token prompt to reach the ML node from 288 to 138 ms (p50).

## Motivation

Hosts are independent operators, so a gateway usually reaches them over a real network. The delay is paid before the model starts, so it adds directly to the time to first token.

## Impact

- Affected components: the gateway's deployment (`devshard/cmd/gateway/deploy/docker-compose.devshard-gateway.yml`), possibly the participant proxy
- Who is impacted (developers, hosts): developers who send large prompts through a gateway that is far from the host
- Which metric is expected to improve and how much: time to first token by about 190 ms at 30k tokens and 240 ms at 100k tokens at p50, with a 50 ms round trip

## Detailed description

Requests were sent one at a time, with 25 ms of delay added in each direction between the gateway and the participant proxies. "Request path" is the time from the client sending the request to its arrival at the ML node's nginx.

| prompt | request path, default, p50 / p99 | request path, setting at 0, p50 / p99 | client's first token, default to 0, p50 | requests per setting |
| --- | --- | --- | --- | --- |
| 1k tokens | 47 / 124 ms | 45 / 72 ms | 282 to 277 ms | 20 (18 matched for the request path) |
| 30k tokens | 169 / 178 ms | 70 / 82 ms | 718 to 532 ms | 12 |
| 100k tokens | 288 / 372 ms | 138 / 218 ms | 1204 to 963 ms | 12 |

The change in the client's first token is larger than the change in the request path at 30k and 100k. We did not look into the difference; with 12 requests per row, part of it may be noise in the model's own time.

Setup: `devshard/v7` at eca316c49, the `local-test-net` compose stack on one GPU server, two participants, one gateway, one escrow, Qwen2.5-7B-Instruct-AWQ on vLLM 0.25.1. The network delay was added with `netem`.

Where in the code: no file on `devshard/v7`, `main` or `upgrade-v0.2.18` sets this kernel parameter, so containers run with the Linux default of 1. The gateway's compose file is `devshard/cmd/gateway/deploy/docker-compose.devshard-gateway.yml` on `devshard/v7`.

Not separated: we changed the setting on both ends at once. The gateway sends the prompt, so we assume its side is the one that matters.

To reproduce:

1. Start the `local-test-net` stack with a real model and add 25 ms of delay in each direction between the gateway and the participant proxies.
2. Send streamed requests with 30k and 100k tokens one at a time, and capture packets at the client and at the ML node's nginx.
3. Set `net.ipv4.tcp_slow_start_after_idle=0` in the gateway and proxy containers and repeat.

## Expected outcome

- A large prompt on an idle connection needs fewer round trips to upload.
- Backward compatible; no protocol change.

## Proposed approach

- Add `sysctls: ["net.ipv4.tcp_slow_start_after_idle=0"]` to the gateway service in `devshard/cmd/gateway/deploy/docker-compose.devshard-gateway.yml` and describe it in the gateway's operations doc. A gateway that runs outside that compose file has to set it on its machine.
- Before the pull request, repeat the test with the setting on the gateway only and on the proxy only.
- Alternative: keep connections busy so that they never count as idle. We rejected this because it sends traffic all the time to every host.
- Also not measured: a real long-distance link with packet loss, TLS, and several requests at once, where a connection is idle less often.
- Suggested base branch: `devshard/v7`, because the new gateway and its compose file exist only there.

</div>

---

## 💬 Comments (1)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/kaileido">@kaileido</a></span>
    <span class="issues-meta-item">commented 2026-12-29 08:05 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I'm working on this and will open a pull request with before and after measurements on real containers.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2631](https://github.com/gonka-ai/gonka/issues/2631) every hour.
