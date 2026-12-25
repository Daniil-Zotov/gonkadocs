---
title: "#2551 — [BUG] dapi exits at start when loading the config takes more than 5 seconds"
source: https://github.com/gonka-ai/gonka/issues/2551
issue_number: 2551
synced_at: 2026-12-25T06:26:35Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] dapi exits at start when loading the config takes more than 5 seconds
    <span class="issues-number">#2551</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-22 17:28 UTC</span>
    <span class="issues-meta-item">2 comments</span>
    <span class="issues-meta-item">Updated 2026-12-23 04:28 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary
One 5 second deadline covers the SQLite bootstrap, the migration of the dynamic config and the node config load. When these steps together take longer, dapi exits with `context deadline exceeded`.

## Impact
- Affected: a host whose API node starts slowly. With `restart: always`, as in `deploy/join`, Docker starts dapi again, and it can fail the same way. With `DEBUG` set, the start script keeps the container up without a running dapi.
- Likelihood: intermittent.
- Component: `decentralized-api`.

## Detailed description
Seen on a rented GPU machine on 2026-12-22, at three starts:

```
07:41:33 error loading node config: context deadline exceeded
08:01:30 Error bootstrapping local SQLite DB: context deadline exceeded
08:02:43 Error bootstrapping local SQLite DB: context deadline exceeded
```

They failed about 6, 12 and 17 seconds after the start of the config load. A slow disk is the suspected reason; it was not measured.

To reproduce, delay `BootstrapLocal` in `decentralized-api/apiconfig` by more than 5 seconds and load the config: `LoadConfigManagerWithPaths` returns `context deadline exceeded`.

</div>

---

## 💬 Comments (2)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tonielivegood">@tonielivegood</a></span>
    <span class="issues-meta-item">commented 2026-12-23 03:54 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I'd like to take #2551. Would you accept independent bounded stage deadlines and a deterministic local regression test? Please confirm the preferred timeout/branch and contributor-reward eligibility.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/qdanik">@qdanik</a></span>
    <span class="issues-meta-item">commented 2026-12-23 04:28 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tonielivegood fixed in https://github.com/gonka-ai/gonka/pull/2553</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2551](https://github.com/gonka-ai/gonka/issues/2551) every hour.
