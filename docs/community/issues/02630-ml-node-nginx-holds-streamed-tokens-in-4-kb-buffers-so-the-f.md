---
title: "#2630 — ML node nginx holds streamed tokens in 4 KB buffers, so the first token is about 0.1 s late and text arrives in bursts"
source: https://github.com/gonka-ai/gonka/issues/2630
issue_number: 2630
synced_at: 2027-01-01T02:53:00Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-closed"><svg viewBox="0 0 16 16"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"/></svg></span>
    ML node nginx holds streamed tokens in 4 KB buffers, so the first token is about 0.1 s late and text arrives in bursts
    <span class="issues-number">#2630</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Closed</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-29 08:05 UTC</span>
    <span class="issues-meta-item">2 comments</span>
    <span class="issues-meta-item">Updated 2026-12-31 11:32 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">

## Summary

The nginx in front of the ML node (`deploy/join/nginx.conf`) buffers streamed answers. On nginx 1.28.0, which `release/v0.2.17` pins, the first token leaves nginx only after 4 to 6 later tokens have been generated, and the rest arrive in groups of about six. Setting `proxy_buffering off` and HTTP/1.1 towards the ML node removed the delay with a real model.

## Motivation

The delay grows with the time between tokens and with pauses in the model, so it is worst when a node is busy. `main` and `upgrade-v0.2.18` already pin nginx 1.30.7, which behaves better, but `nginx.conf` still does not say that streams must not be buffered, and a host that keeps its old container stays on 1.28.0.

## Impact

- Affected components: `deploy/join/nginx.conf`, used by the `inference` service in `deploy/join/docker-compose.mlnode.yml`
- Who is impacted (developers, hosts): developers who stream answers; hosts whose ML node runs behind this nginx
- Which metric is expected to improve and how much: on nginx 1.28.0, time to first token by 93 to 135 ms at p50 for one request at a time, and by about 1.5 to 1.8 s in bursts of long prompts. The gain on nginx 1.30.7 with a real model is not measured.

## Detailed description

Delay added by nginx to the first token, p50 / p95, with about 23 ms between tokens when the model is not busy:

| prompt | concurrent requests (sample) | shipped config, nginx 1.28.0 | `proxy_buffering off` and HTTP/1.1 |
| --- | --- | --- | --- |
| 43 tokens | 1 (5 requests) | 93 / 114 ms | 0.1 / 0.2 ms |
| 43 tokens | 32 (32 requests) | 114 / 195 ms | 0.0 / 0.1 ms |
| about 3650 tokens | 1 (5 requests) | 135 / 136 ms | 0.1 / 0.5 ms |
| about 3650 tokens | 8 (16 requests) | 1545 / 1659 ms | 0.1 / 0.9 ms |
| about 3650 tokens | 32 (32 requests) | 1728 / 1896 ms | 0.1 / 0.7 ms |

The answers in this table were 50 tokens long; 500-token answers gave the same picture. The concurrent long-prompt rows are bursts in which all requests start at once, and the samples are small, so read them as examples of the size. In those bursts the model pauses between tokens, and held tokens wait through the pauses.

Setup: `ghcr.io/gonka-ai/mlnode:4.0.0-sigma5` with nginx 1.28.0 and the `release/v0.2.17` compose file and `nginx.conf`, Qwen2.5-7B-Instruct on one 48 GB GPU. The request body had the fields devshardd sends (logprobs with five alternatives, token ids), which makes one token event about 680 bytes. The client was a script that connected to nginx directly. Times come from packet captures before and after nginx.

We saw the same effect through the whole chain (gateway, participant proxy, versiond-router, versiond, devshardd, ML node; `devshard/v7` at eca316c49, mlnode 3.0.16, nginx 1.28.0, one request at a time): tokens reached devshardd in bursts, with a gap of 0 ms at p50 and 80 ms at p99, and with buffering off they came 8.3 ms apart, which is the model's own pace.

Where in the code: the port 5000 server in `deploy/join/nginx.conf:49-74` sets neither `proxy_buffering` nor `proxy_http_version`. The file is identical on `main`, `upgrade-v0.2.18` and `devshard/v7`. The image is `nginx:1.30.7` on `main` and `upgrade-v0.2.18` (commit 84b27e046) and `nginx:1.28.0` on `devshard/v7`.

About nginx 1.30.7: since 1.29.7 nginx uses HTTP/1.1 to the upstream by default ([nginx CHANGES](https://nginx.org/en/CHANGES-1.30)). We tested 1.30.7 only against a simulated model server. There it removed the hold for short prompts, but the first token of some long prompts was still held. This has to be repeated with a real model.

To reproduce:

1. Start `docker-compose.mlnode.yml` from `release/v0.2.17` and load a model.
2. Send streamed chat requests to port 5000 with `logprobs: true`, `top_logprobs: 5` and `return_token_ids: true`.
3. Capture packets on both sides of nginx and compare the time each event arrives with the time it leaves.
4. In the port 5000 server, add `proxy_buffering off;`, `proxy_http_version 1.1;` and `proxy_set_header Connection "";` to both locations, run `nginx -s reload` and repeat.

## Expected outcome

- nginx passes each event on when it arrives, whichever nginx version the host runs.
- Backward compatible. Hosts must update `deploy/join` and reload or recreate the `inference` container; a chain upgrade alone does not do that.

## Proposed approach

- Add the three lines above to both locations of the port 5000 server. This is the change we measured on 1.28.0. The port 8080 server has the same gap; we did not measure it.
- Tell hosts in the release notes to update `deploy/join` and recreate the `inference` container.
- Alternative: the ML node sends `X-Accel-Buffering: no` on event streams. That ships with the ML node image and needs no change by the host, but we did not test it with a real model.
- To check before merging: a slow reader with a real vLLM. With buffering off nginx no longer absorbs the backlog, and we have not measured what vLLM does then.
- Suggested base branch: `upgrade-v0.2.18`, because hosts take `deploy/join` from the release.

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
    <span class="issues-meta-item">commented 2026-12-31 11:32 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Closing: <code>upgrade-v0.2.18</code> already pins nginx 1.30.7 (84b27e046), which removes the delay described here, and adding <code>proxy_buffering off</code> on top of it is not worth it for speed.</p>
<p>Measured with a real model (Qwen2.5-7B-Instruct on one L40, <code>mlnode:4.0.0-sigma5-cu12</code>, client connected to nginx on port 5000, one run per cell, concurrency 1, 8 and 32):</p>
<ul>
<li>The median delay nginx adds is 0.05 to 0.19 ms with and without <code>proxy_buffering off</code>.</li>
<li>With the shipped config at most 0.7% of tokens wait for the next one, and on short prompts the worst wait was about 26 ms. On long prompts under load the first token waited up to about 0.3 s in 4 of 96 requests (concurrency 8) and 2 of 160 (concurrency 32); with buffering off the worst was 6.7 ms.</li>
<li>The nginx 1.28.0 control still shows the delay: 91 ms to the first token, then tokens in groups about 110 ms apart.</li>
<li>The HTTP/1.1 lines proposed above are not needed on 1.30.7: every request already reached the ML node as HTTP/1.1.</li>
</ul>
<p>Buffering off also changes what happens when a client stops reading (32 streams of 8000 tokens). With the shipped config vLLM finishes every answer into nginx temporary files and nginx closes the connections about a minute after generation ends. With buffering off nginx closes them during generation (default <code>send_timeout</code> of 60 s) and vLLM stops at about 104k of about 265k tokens.</p>
<p>The path through devshardd and a real network was not measured.</p>
<p>A host gets nginx 1.30.7 only after updating <code>deploy/join</code> and recreating the <code>inference</code> container; one that keeps the old container stays on 1.28.0.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2630](https://github.com/gonka-ai/gonka/issues/2630) every hour.
