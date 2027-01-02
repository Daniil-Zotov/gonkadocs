---
title: "#2655 — dapi: an ML node that is silent at the end of PoC generation stays FAILED in the validation although it answers again, the host casts no votes"
source: https://github.com/gonka-ai/gonka/issues/2655
issue_number: 2655
synced_at: 2027-01-02T15:29:53Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    dapi: an ML node that is silent at the end of PoC generation stays FAILED in the validation although it answers again, the host casts no votes
    <span class="issues-number">#2655</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a> opened 2026-12-31 16:44 UTC</span>
    <span class="issues-meta-item">2 comments</span>
    <span class="issues-meta-item">Updated 2027-01-01 07:07 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span></div>
</div>

<div class="issues-content" markdown="1">
**Version:** `upgrade-v0.2.18` (`b4b5664de`), the same code is in `release/v0.2.17` and `main`. Reproduced on testnet-3 on 2026-12-31 with a QA build, the files named below are the same as in this commit.

## Summary
- **An ML node that misses one status check near the end of PoC generation and is still silent when the generation ends is marked FAILED. During the validation it is not asked again, although it answers before the validation starts.**
- If it is the only working node of the host, the host casts no votes in this stage.

## Observed (testnet-3)
The ML node was paused for 75 s and was back about 10 s before the validation. "1" and "2" are the points of the suggested fix:

| Stage | Host | API | Node FAILED (UTC) | Asked again | Votes |
|---|---|---|---|---|---|
| 210040 | A | without the fix | 10:37:05 | not once until the end of the validation | **0** |
| 210040 | B | 1 | 10:37:57 | 10:38:52, answers | 3 of 3 |
| 211120 | B | without the fix | 12:16:41 | not once until the end of the validation | **0** |
| 211120 | A | 1 | 12:16:42 | 12:17:37, answers | 4 of 4 |
| 213280 | B, C | 1, second node switched off | 15:34:46 | 15:35:41, 15:36:41, 15:37:41, each answer dropped, the next one too late | **0** |
| 213640 | B, C | 1 and 2, second node switched off | 16:06:46 | 16:07:41, answers | 3 of 3 each |

Without the fix: 33 refused transitions per stage, then `no nodes available for PoC validation after retries`.

## Cause
- `decentralized-api/broker/broker.go:1690`, `nodeStatusQueryWorker`: a scan every 60 s, a node whose `StatusTimestamp` is younger than 60 s is skipped.
- In the validation `TransitionPoCToValidatingCommandV2` is sent with every block (first 4/5 of the phase) and refused because the node is FAILED (`broker/node_worker_commands.go:480`). The refused result still sets `StatusTimestamp` to now (`broker/commands.go:286`), so the node is not old enough for the next check.

## Impact
The host does not lose weight for the missing votes. But a silent host still counts in the total, and a participant needs more than 50 % of it. In stage 213280 two hosts were silent because their node stayed FAILED and one had its only node kept for inference: 2175 of 7250 (30 %), `No majority and no guardians. Rejecting`, the chain carried the old weights. Without a majority the guardians decide, testnet-3 has none.

## Suggested fix
1. In `nodeStatusQueryWorker` do not skip FAILED nodes, the same as UNKNOWN ones.
2. Do not move `StatusTimestamp` when a refused transition did not change the status.

1 alone is not enough. The results of a scan are applied only after all nodes are asked. If a switched-off node is asked after the good one, its 5 s timeout leaves time for a refused transition, and the good result is dropped as `older than current` (`broker/state_commands.go:370`). Local runs with the real broker and a second node switched off, 8 each: with 1 only the node did not come back in 5 of 8, with both it was back after 55 s in all 8.

</div>

---

## 💬 Comments (2)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a></span>
    <span class="issues-meta-item">commented 2026-12-31 16:45 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian severity low, put on v0.3. Small change in the dapi broker, fits up-for-grabs.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/rsafarpour1991">@rsafarpour1991</a></span>
    <span class="issues-meta-item">commented 2027-01-01 07:07 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Hi, I’d like to take #2655 for v0.3 if it’s unclaimed. I’d cover both parts of the reporter’s reproduction in Go: polling FAILED nodes during validation and preserving StatusTimestamp when a transition is refused. I’d add a two-node regression test with a delayed peer to verify that a recovered node’s valid response is applied while genuinely stale updates are still rejected.</p>
<p>I propose a fixed reward of <strong>US$500 equivalent</strong> for this scope, estimated at <strong>2–3 working days</strong> after confirmation. Could you confirm whether this is available and eligible for contributor rewards, including whether the program permits participation and USDT payment for a developer based in Iran? I understand payout requires governance approval and will wait for scope and eligibility confirmation before starting.</p>
<p>Thanks, Reza</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2655](https://github.com/gonka-ai/gonka/issues/2655) every hour.
