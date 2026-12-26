---
title: "#2584 — [TASK] Load scenario: a host is not punished for faults it did not cause"
source: https://github.com/gonka-ai/gonka/issues/2584
issue_number: 2584
synced_at: 2026-12-26T01:20:07Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [TASK] Load scenario: a host is not punished for faults it did not cause
    <span class="issues-number">#2584</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-24 10:53 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-24 10:53 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
### What and why

A host can get a miss, a negative vote or a routing restriction for something it did not do: the client sent a bad request, or the validator's own ML node failed. The v7 load harness (#2396) has no scenario that checks this. On devshard/v7 one such case happens today: a host whose ML node rejects a malformed request signs no Finish, and the timeout vote gives it a miss. #1903 fixes that case.

### Done criteria

- [ ] A load scenario sends requests the ML nodes reject with 400 or 422, makes one host return empty streams, and fails validators' ML nodes while they replay an answer.
- [ ] The scenario fails when a host gets a miss, a negative vote or a routing restriction for a client's bad request, or when a validator votes against an executor because its own node failed.
- [ ] It runs green on devshard/v7, with the case #1903 fixes marked as a known bug.

### Context

#2396, #1903

Fix: #2580

</div>

---

> 🔄 **Auto-synced** from [Issue #2584](https://github.com/gonka-ai/gonka/issues/2584) every hour.
