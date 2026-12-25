---
title: "#2554 — [BUG] dapi writes secrets and epoch seeds to its log"
source: https://github.com/gonka-ai/gonka/issues/2554
issue_number: 2554
synced_at: 2026-12-25T06:26:37Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] dapi writes secrets and epoch seeds to its log
    <span class="issues-number">#2554</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-22 18:58 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-22 18:58 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

Thirteen log calls in `decentralized-api` print a value that should stay out of the log: the keyring password, the private worker key or an epoch seed. They run at the Info level, so they are active in a default installation.

## Motivation

Logs are shared for support and collected by monitoring, so they must not hold these values.

## Impact

- Who is affected (hosts, developers, validators): hosts that run dapi.
- Is the effect network-wide or limited: limited to each host's own log.
- Likelihood (common, intermittent, or edge case): common; some of the lines are written at every start.
- Affected components: `decentralized-api` (`apiconfig`, `cosmosclient`, `internal/seed`, `internal/startup`, `internal/server/admin`).

## Detailed description

Some calls pass the whole config or the whole seed record to the logger. Four lines in `HydrateFromDB` build a cleaned copy and then log a value that was not cleaned. The lines should keep their message and their other fields, such as the epoch and the height, and leave these values out.

#2301 and #2303 cover the database export, the static config file and the start script; they do not change these lines.

</div>

---

> 🔄 **Auto-synced** from [Issue #2554](https://github.com/gonka-ai/gonka/issues/2554) every hour.
