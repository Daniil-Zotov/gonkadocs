---
title: "#2467 — dapi: final-window StoreCommit can land in the same block as the previous one and is rejected (only one commit per block allowed): QA"
source: https://github.com/gonka-ai/gonka/issues/2467
issue_number: 2467
synced_at: 2026-12-24T03:27:55Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-closed"><svg viewBox="0 0 16 16"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"/></svg></span>
    dapi: final-window StoreCommit can land in the same block as the previous one and is rejected (only one commit per block allowed): QA
    <span class="issues-number">#2467</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Closed</span>
    <span class="issues-meta-item"><a href="https://github.com/tcharchian">@tcharchian</a> opened 2026-12-16 19:56 UTC</span>
    <span class="issues-meta-item">2 comments</span>
    <span class="issues-meta-item">Updated 2026-12-17 00:18 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
*(empty)*
</div>

---

## 💬 Comments (2)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tcharchian">@tcharchian</a></span>
    <span class="issues-meta-item">commented 2026-12-16 19:57 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>https://github.com/gonka-ai/gonka/pull/2428 merged</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tcharchian">@tcharchian</a></span>
    <span class="issues-meta-item">commented 2026-12-17 00:18 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Closing this one: we track QA on the pull request itself, so separate QA issues aren't needed. The fix is in #2428, which is in the v0.2.18 project with the status "PR is merged -&gt; Ready for QA". QA picks it up from there. The parent issue #2201 stays open until v0.2.18 is live.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2467](https://github.com/gonka-ai/gonka/issues/2467) every hour.
