---
title: "#2615 — [BUG] devshard: a host dials a moved peer at the URL cached when the escrow was warmed"
source: https://github.com/gonka-ai/gonka/issues/2615
issue_number: 2615
synced_at: 2026-12-30T01:56:42Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] devshard: a host dials a moved peer at the URL cached when the escrow was warmed
    <span class="issues-number">#2615</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/qdanik">@qdanik</a> opened 2026-12-27 23:04 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-29 13:10 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

On `devshard/v7`, a devshard host builds its client for a peer from the URL in `escrow_cache`, recorded when the escrow was warmed, before it asks the chain. After the peer changes its `InferenceUrl`, a host that restarts, or that builds a client while it holds no connection to that peer, dials the old address.

## Motivation

Hosts move: a new domain, a new IP, another machine. Repair probes and timeout verification go through this client, and a verifier that cannot attach to the executor counts it as unreachable and accepts the timeout.

## Impact

- Who is affected (hosts, developers, validators): the host that moved, and the other hosts of the escrows it is in.
- Is the effect network-wide or limited: limited to escrows that include the moved host and were warmed before the move.
- Likelihood (common, intermittent, or edge case): edge case, after a host changes its address.
- Affected components: `devshard/cmd/devshardd/session` (host-to-host peer resolver). A connection already held also keeps the old URL; that is in the transport registry and is addressed by #2029.

## Detailed description

- `HostManager.peerResolver` calls `cachedSlotURL` first and calls `GetHostInfo` only when the cached URL is empty. `escrow_cache` gets its slot URLs when the escrow is warmed, and a later change of a participant's `InferenceUrl` does not rewrite them.
- To reproduce: store a session and an `escrow_cache` row holding one URL per slot, have the chain return a different URL per slot, and run `RecoverSessions`. The peer connections of the recovered session are built for the cached URLs.

</div>

---

> 🔄 **Auto-synced** from [Issue #2615](https://github.com/gonka-ai/gonka/issues/2615) every hour.
