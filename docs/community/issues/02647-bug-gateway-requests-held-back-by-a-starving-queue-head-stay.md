---
title: "#2647 — [BUG] gateway: requests held back by a starving queue head stay queued after the head leaves"
source: https://github.com/gonka-ai/gonka/issues/2647
issue_number: 2647
synced_at: 2027-01-01T20:02:45Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] gateway: requests held back by a starving queue head stay queued after the head leaves
    <span class="issues-number">#2647</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/hotandcold109-glitch">@hotandcold109-glitch</a> opened 2026-12-31 01:17 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-31 01:17 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary
Once the first queued request of a model has waited half its admission wait, or has been passed 64 times, no other request of that model may pass it. If that request then leaves the queue unadmitted, because its wait ran out or its client disconnected, nothing looks at the queue again. The requests it held back stay queued although they fit, until another request finishes or their own wait runs out and they get a 429.

## Motivation
The rule that lets nothing pass a starving head is meant to protect that head. After the head is gone there is nobody left to protect, and the requests behind it wait for no reason.

## Impact
- Who is affected: clients of a gateway whose queue holds a large request with smaller ones of the same model behind it.
- Is the effect network-wide or limited: one model on one gateway process at a time.
- Likelihood: edge case. The model must be short of tokens, input or output, and not of request slots, and the head must leave without being admitted. I have no numbers from a live gateway.
- Affected components: `devshard/cmd/gateway/limits` on `devshard/v7`.

## Detailed description
`GatewayLimiter.promoteLocked` admits queued requests that fit. It runs when a request joins the queue, when one is released and when the limits are changed. `GatewayLimiter.dequeue`, which removes a request that timed out or was cancelled, does not call it.

To reproduce, with a budget of 100 input tokens for one model:

1. One request holds 60 tokens and keeps running.
2. A request for 50 tokens arrives. It does not fit and becomes the head of the queue.
3. Half of the admission wait passes (150 s with the default 300 s).
4. A request for 10 tokens arrives. It fits (60 + 10), but may not pass the head, so it is queued.
5. The client of the 50-token request disconnects.

Expected: the 10-token request is admitted at once. 60 of 100 tokens are in use and nobody is ahead of it.

Actual: it stays queued until the 60-token request finishes or another request of any model is queued or released. If neither happens within its wait, it is refused with a 429. Until the held-back request has itself waited half its admission wait, a new request that arrives and fits is admitted ahead of it.

</div>

---

> 🔄 **Auto-synced** from [Issue #2647](https://github.com/gonka-ai/gonka/issues/2647) every hour.
