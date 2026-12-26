---
title: "#2528 — [BUG] gateway: a host that stalls mid-answer and then resumes is never ejected"
source: https://github.com/gonka-ai/gonka/issues/2528
issue_number: 2528
synced_at: 2026-12-26T14:18:02Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] gateway: a host that stalls mid-answer and then resumes is never ejected
    <span class="issues-number">#2528</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/yaUrich">@yaUrich</a> opened 2026-12-20 08:06 UTC</span>
    <span class="issues-meta-item">4 comments</span>
    <span class="issues-meta-item">Updated 2026-12-25 19:57 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

A host that goes silent in the middle of every answer and then finishes it is never withheld by the gateway. The pause can be longer than `engine_inter_chunk_stall_ms` (30 s). Each such answer counts as a success. [`capacity.md` L139](https://github.com/gonka-ai/gonka/blob/798ed9fa2a03b733f8e8e04ebeb33eb4a21570a3/devshard/cmd/gateway/docs/capacity.md?plain=1#L139) says that a host that stalls again and again "is the outlier detector's to withhold".

## Motivation

The client gets the first words fast and then waits. The race has already picked its winner, so no other host steps in. Keeping such a host out of routing is the only protection left, and it does not react.

## Impact

- Who is affected: developers whose requests land on such a host.
- Is the effect network-wide or limited: limited to the answers of that host, on every gateway that uses it.
- Likelihood: edge case. It needs a host whose stream pauses and resumes.
- Affected components: gateway `engine` (race outcome, perf sample), `perf` (ejection).

## Detailed description

Setup: Community DevNet, gateway `v6.1.0-rc3`, no engine or ejection overrides in its environment. Five hosts served `Qwen/Qwen3-8B`. On one of them, a proxy in front of the model backend held each stream for 45 s after the first content.

| 18.12.2026, UTC | Attempts on the host | Answers with a pause over 41 s | Success | `stalled` | Ejections |
|---|---|---|---|---|---|
| 11:55–13:45, pauses on | 3181 | 3175 | 3175 | 0 | 0 |
| 13:55–15:45, pauses off | 2270 | 0 | 2263 | 0 | 0 |

- The gateway saw the pauses: they are in `devshard_gateway_participant_max_inter_chunk_seconds`.
- 3167 of the 3175 paused answers went to clients.
- Ejection works for other faults. When the same proxy dropped the connections, the host was ejected for 104 of 120 minutes.

Where it comes from:

- An attempt becomes `stalled` only if it was cancelled ([`report.go` L136](https://github.com/gonka-ai/gonka/blob/798ed9fa2a03b733f8e8e04ebeb33eb4a21570a3/devshard/cmd/gateway/engine/report.go#L136)). An answer that resumes ends as `won`.
- `responsive` does not look at the pause ([`judgement.go` L47](https://github.com/gonka-ai/gonka/blob/798ed9fa2a03b733f8e8e04ebeb33eb4a21570a3/devshard/cmd/gateway/engine/judgement.go#L47)). The sample is positive and clears the run of failures.

The same result in the engine's race simulator, on the `v6.1.0-rc3` code (798ed9fa2):

- 30 races with one host: content, 45 s of silence on the virtual clock, the rest of the answer.
- 30 of 30 attempts ended as `won` with a positive sample. The host was not ejected.
- With the same samples marked unresponsive, the tracker ejected the host.

The test gives the same result on `v6.1.1` and on the current `devshard/v7` branch.

How to reproduce: put the proxy from paranjko/external-test-lab#415 in front of a host's model backend and switch it to `stall`. Send requests through the gateway.

Possible fix: record an unresponsive sample when the longest pause of a finished answer (`MaxChunkGap`) reaches the stall limit.

Related: #1798 covers the older `devshardctl` gateway and asks to cancel a stalled stream. This report is about the host's health record in `cmd/gateway`.

</div>

---

## 💬 Comments (4)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/chenyiheng162-byte">@chenyiheng162-byte</a></span>
    <span class="issues-meta-item">commented 2026-12-22 15:26 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I'd like to take this. I have a fix with a regression test against devshard/v7 and will open a PR now.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/qdanik">@qdanik</a></span>
    <span class="issues-meta-item">commented 2026-12-23 04:29 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@yaUrich I believe this issue will be fixed by @akup in upcoming devshard/v7</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/chenyiheng162-byte">@chenyiheng162-byte</a></span>
    <span class="issues-meta-item">commented 2026-12-25 11:43 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@qdanik Thanks for the pointer. I don't see this fix in <code>devshard/v7</code> yet (checked at <code>ee92de8c8</code>).</p>
<p>@akup Are you already working on it? If not, #2548 is ready for review. It records a finished answer as unresponsive if it paused for <code>engine_inter_chunk_stall_ms</code> or longer after its first content, so the outlier detector can act on that host. It has a regression test and merges cleanly into the current <code>devshard/v7</code>. Its workflows are waiting for a maintainer to approve the run.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/kaileido">@kaileido</a></span>
    <span class="issues-meta-item">commented 2026-12-25 19:57 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I opened #2593 for this. It follows progress (content or new logprobs) instead of the gap between chunks, so empty chunks do not hide a stall, a host that never resumes is judged at the threshold while the answer is still running, and pauses during proof-of-compute generation are excused. It ships with charging off (<code>engine_mid_answer_stall_ms</code> = 0) and counts stalls per host, so the threshold can be chosen from data.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2528](https://github.com/gonka-ai/gonka/issues/2528) every hour.
