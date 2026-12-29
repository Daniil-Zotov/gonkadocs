---
title: "#2632 — Signed chat stream holds each token group until the next token arrives, so streamed text runs about three tokens behind"
source: https://github.com/gonka-ai/gonka/issues/2632
issue_number: 2632
synced_at: 2026-12-29T21:19:55Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Signed chat stream holds each token group until the next token arrives, so streamed text runs about three tokens behind
    <span class="issues-number">#2632</span>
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

On `devshard/v7` the host sends signed answer tokens in groups, and a full group leaves only when the next token has arrived. The first token therefore waits for the second one, and later tokens reach the client about three token intervals late (p50). This is written down as intended in the design doc. The issue asks whether a full group can be sent at once, and whether a group of five is the right default.

## Motivation

This code is on `devshard/v7` only, so it can still change before that version is released. The delay is counted in tokens, so it is longer on slower models. In the shipped stack it is covered by two larger delays, in `versiond-router` and in the ML node's nginx, each with its own issue. Once those are fixed, this one becomes visible.

## Impact

- Affected components: `devshard` (host transport)
- Who is impacted (developers, hosts): developers who stream answers through a v7 gateway
- Which metric is expected to improve and how much: time to first token by up to one token interval, and the delay of each token by about one interval if full groups leave at once. Both are estimates from the code, not measurements.

## Detailed description

Delay from the ML node's nginx sending a token to the client receiving it, with the router and nginx delays switched off (`option http-no-delay` in the router, `proxy_buffering off` and HTTP/1.1 in nginx):

| concurrent requests | time between tokens | first token, p50 / p99 | every token, p50 / p99 |
| --- | --- | --- | --- |
| 1 | 8.3 ms | 6.0 / 12.8 ms (30 requests) | 26 / 60 ms (3000 tokens) |
| 64 | about 35 ms | 37 / 206 ms | 107 / 355 ms |

At p50 every token is about 3.1 intervals late at both load levels. This is what the grouping rule predicts, but on the real stack we did not run a build without the hold, so the link to this code is an inference.

Where in the code (`devshard/v7` at eca316c49):

- `devshard/transport/chat_frame_sink_schedule.go:195` sends the open group only when another content token comes in.
- `devshard/transport/chat_gzip.go:22` sets the first group to 1 token, and `devshard/types/config.go:31` sets later groups to 5 (`DefaultChatFrameJoin`, which must match the chain's default).
- `devshard/transport/chat_gzip.go:14` limits the wait to 15 seconds, so when the model pauses, a held group can wait that long.
- `devshard/docs/chat-frame-signature-design.md`, section "Chunks (transport)", describes the rule: "Time to the first byte on the wire is time to the second token."

`main` and `upgrade-v0.2.18` do not have this code.

Setup: the `local-test-net` compose stack on one GPU server, two participants, one gateway, one escrow, Qwen2.5-7B-Instruct-AWQ on vLLM 0.25.1. Times come from packet captures.

To reproduce:

1. Start the `local-test-net` stack from `devshard/v7` with a real model.
2. Set `option http-no-delay` in the routers, and `proxy_buffering off` with HTTP/1.1 in the ML node's nginx. Without this the hold is hidden.
3. Send streamed requests, capture packets at the ML node's nginx and at the client, and divide each token's delay by the time between tokens.

## Expected outcome

- The first token leaves the host when it is ready, and a full group does not wait for another token.
- The signature format does not have to change: the design doc says that signatures cover finished events and not the way they are grouped for transport.

## Proposed approach

- Send a group as soon as it is full. `[DONE]` would then sometimes travel in a small frame of its own instead of joining the last group.
- Separately, decide on the group size. A smaller `Join` lowers the delay further and costs more frames and weaker compression. `Join` is set by the chain per escrow (#2424), so the default can only change together with the chain's.
- Existing tests in `devshard/transport` describe the current rule and would have to change with it.
- Not measured: either change with a real model, the extra bytes and CPU, and whether the gateway's verifier accepts every new frame layout. These have to be known before a pull request.
- #2317 and #2102 are open and also change `devshard/transport/chat_gzip.go`, so whichever lands second needs a rebase.
- Suggested base branch: `devshard/v7`.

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

> 🔄 **Auto-synced** from [Issue #2632](https://github.com/gonka-ai/gonka/issues/2632) every hour.
