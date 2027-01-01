---
title: "#2617 — [BUG] mlnode: after a short network drop the PoC callback backlog no longer fits its timeout, and the node delivers nothing more"
source: https://github.com/gonka-ai/gonka/issues/2617
issue_number: 2617
synced_at: 2027-01-01T20:02:58Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] mlnode: after a short network drop the PoC callback backlog no longer fits its timeout, and the node delivers nothing more
    <span class="issues-number">#2617</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/erkancamli">@erkancamli</a> opened 2026-12-28 03:04 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-28 03:04 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

An ML node that loses its connection to the API node for a short time during PoC generation can stop delivering artifacts for the rest of the window. The callback sender puts everything it has buffered into one POST and gives that POST 10 seconds. While a POST fails, more artifacts pile up, so the next one is larger. Once it no longer fits into 10 seconds on that link, it never does again.

## Motivation

In a confirmation PoC the host is then measured mostly by what arrived before the disruption. Below `alpha_threshold` it is excluded and loses the reward of the epoch, although its GPUs kept computing.

## Impact

- Who is affected: hosts whose ML nodes reach the API node over a link that is not much faster than the callback traffic, mostly large fleets that share one uplink.
- Is the effect network-wide or limited: every ML node behind the affected link.
- Likelihood: intermittent, needs a disruption of about 30 seconds or more, or a slow link.
- Affected components: `gonka-vllm-plugins` (`poc/callbacks.py`, `CallbackSender`).

## Detailed description

`CallbackSender.run` on `decode/vlm030` (0b2bb11, gonka-poc 0.2.2):

1. It takes the whole buffer as one payload and posts it with `ClientTimeout(total=10)`.
2. On failure it keeps that payload and retries with a backoff of 1, 2, 4, 8, 16, 30 seconds. New artifacts go to the buffer.
3. When the retry succeeds, the next payload is the whole buffer, now 10 to 60 seconds of artifacts instead of 5. If that needs more than 10 seconds, every retry fails and the buffer keeps growing.

I ran the unmodified class against a local server behind a rate limited link: one node, 150 artifacts per second, a window of 175 seconds, the link down for a while from second 50. "2x" means that the link carries twice the traffic the node needs.

| Link | Down for | Delivered |
| --- | ---: | ---: |
| 2x | 0 s | 97.9% |
| 2x | 30 s | **47.1%** |
| 2x | 60 s | **28.6%** |
| 3x | 30 s | 86.5% |
| 3x | 60 s | **65.0%** |
| 5x | 60 s | **65.0%** |

### A mainnet event that looks like this

Confirmation PoC at height 7712995 (epoch 500, 25 December). Four hosts dropped at the same time, about 10 blocks into the event, and did not recover before it ended. The other hosts were at their usual level. All four were back to normal in the next event at 7716026. MiniMax artifacts from `MsgMLNodeWeightDistribution`:

| Host | 7712995 | 7716026 | Reward in epochs 499 / 500 / 501 (GNK) |
| --- | ---: | ---: | --- |
| `...f8l9za` | 269k | 999k | 23,300 / **0** / 19,324 |
| `...7gqj6q` | 245k | 796k | 14,705 / **0** / 15,804 |
| `...j48768` | 154k | 523k | 12,050 / 5,947 / 13,932 |
| `...4904vl` | 111k | 432k | 10,387 / 5,784 / 11,856 |

The first two were excluded with `failed_confirmation_poc`. None of the 99 ML nodes of these hosts got past 44% of its count in the next event, while for example all 30 nodes of `...vh7v62` were at 98% or more. That is what I would expect when each node gets one or two more callbacks through and then none.

I do not have the logs of these nodes, so I cannot prove that this is the cause. An operator can check for `Callback to ... failed (attempt 1/10` in the vLLM log around 2026-12-25 14:21 UTC.

I have a fix with tests for `gonka-vllm-plugins` and would like to open a PR.

</div>

---

> 🔄 **Auto-synced** from [Issue #2617](https://github.com/gonka-ai/gonka/issues/2617) every hour.
