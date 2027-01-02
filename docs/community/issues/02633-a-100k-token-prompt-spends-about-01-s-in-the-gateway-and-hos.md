---
title: "#2633 — A 100k-token prompt spends about 0.1 s in the gateway and host before it reaches the model"
source: https://github.com/gonka-ai/gonka/issues/2633
issue_number: 2633
synced_at: 2027-01-02T07:51:16Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    A 100k-token prompt spends about 0.1 s in the gateway and host before it reaches the model
    <span class="issues-number">#2633</span>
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

With one request at a time, a 100k-token prompt needs 107 ms (p50) to get from the client to the ML node, and a 1k-token prompt needs 19 ms. Part of the difference is that the gateway and the host each read and rewrite the whole JSON prompt several times.

## Motivation

The time is added to the time to first token of every long request, on top of what the model needs. The gateway also does part of this work while it holds the escrow's session lock, so a long prompt can hold up other requests (#1986).

## Impact

- Affected components: `devshard` (gateway, host, `devshard/user`), `common/completionapi`
- Who is impacted (developers, hosts): developers who send long prompts
- Which metric is expected to improve and how much: the request path of long prompts. No fix was measured, so we do not give a number.

## Detailed description

Request path, from the client sending to arrival at the ML node's nginx, one request at a time: 18.6 / 28.8 ms (p50 / p99, 30 requests) at 1k tokens and 107 ms (p50, 10 requests) at 100k. The first 100k request of a run took more than 12 seconds in both runs. We do not know why, and it is not part of this issue.

Where the time goes (p50, one request at a time):

| stage | 1k tokens | 100k tokens |
| --- | --- | --- |
| transport from gateway to host (router, versiond, authentication) | 3.2 ms | 55 ms |
| gateway: prepare the nonce, which includes hashing the prompt | 3.7 ms | 15.5 ms |
| host: check the prompt hash and sign the receipt | 0.2 ms | 6.9 ms |
| host: rewrite the request body for the ML node | 0.1 ms | 6.0 ms |
| gateway: filter and normalize the request | 0.2 ms | 4.3 ms |
| gateway: sign the envelope | 0.1 ms | 1.5 ms |
| host, after the answer: canonicalize the prompt again | 0.1 ms | 6.2 ms |
| host, after the answer: store the payloads and finish | 3.7 ms | 20 ms |

The largest stage, transport, is not broken down further. We do not know how much of it is copying, authentication or the hops in between.

In CPU profiles of the two hosts at 100k tokens, JSON work was 20 to 27% of the CPU time and SHA-256 0.6 to 3%. The hosts used 0.66 and 1.57 CPU-seconds in 25 seconds, so this costs response time and not capacity.

Where in the code, each of these reads the whole prompt (`devshard/v7` at eca316c49):

- `devshard/user/session.go:2122`: the gateway canonicalizes and hashes it, under the session lock.
- `devshard/host/host.go:2315`: the host canonicalizes and hashes it again to check it.
- `common/completionapi/request.go:28`, called from `devshard/cmd/devshardd/inference/execute.go:40`: the host decodes the body into a map and encodes it again.
- `devshard/cmd/devshardd/inference/execute.go:65`: the host canonicalizes it once more after the answer, to store it.

Setup: the `local-test-net` compose stack on one GPU server with 12 vCPU and no added network delay, two participants, one gateway, one escrow, Qwen2.5-7B-Instruct-AWQ on vLLM 0.25.1. Stage times come from timing probes added to the code, the request path from packet captures.

To reproduce:

1. Start the `local-test-net` stack from `devshard/v7` with a model that accepts 100k tokens.
2. Send streamed requests of 1k and 100k tokens one at a time, and capture packets at the client and at the ML node's nginx.
3. Take a CPU profile of the gateway and of `devshardd` during the 100k run.

## Expected outcome

- Each process parses a prompt once and reuses the result.
- No change to the hash or to the signed bytes. Backward compatible.

## Proposed approach

- First profile the transport stage at 100k tokens, because it is half of the total and its content is unknown.
- In the gateway, compute the prompt hash once per request before the session lock is taken, and reuse it for every attempt that sends the same body.
- In the host, keep the canonical prompt from the hash check and store that, instead of building it again after the answer. This holds one more copy of the prompt in memory while the model answers.
- Alternative: a faster JSON library. We rejected it as a first step because it keeps the repeated work, and the canonical form must stay byte for byte the same.
- Not measured: any of these changes, and 100k-token prompts at more than 64 concurrent requests.
- Suggested base branch: `devshard/v7`, because the gateway exists only there.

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

> 🔄 **Auto-synced** from [Issue #2633](https://github.com/gonka-ai/gonka/issues/2633) every hour.
