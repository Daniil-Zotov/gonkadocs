---
title: "#2481 — devshard v7 gateway: deploy compose doesn't set DEVSHARD_NODE_MANAGER_ADDR"
source: https://github.com/gonka-ai/gonka/issues/2481
issue_number: 2481
synced_at: 2026-12-21T09:09:18Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    devshard v7 gateway: deploy compose doesn't set DEVSHARD_NODE_MANAGER_ADDR
    <span class="issues-number">#2481</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/maria-mitina">@maria-mitina</a> opened 2026-12-17 15:49 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-17 15:50 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span></div>
</div>

<div class="issues-content" markdown="1">
The v7 gateway compose file (`devshard/cmd/gateway/deploy/docker-compose.devshard-gateway.yml`) runs the gateway in its own container on `join_default`, but nothing sets `DEVSHARD_NODE_MANAGER_ADDR`. The default `localhost:9400` can't reach the node manager there; it's at `api:9400`.

Seen on gonka-testnet-4 (`devshard/v7` @ `c1a16d70b`):

```
"msg":"runtime_config: long-poll failed","err":"... dial tcp 127.0.0.1:9400: connect: connection refused"
"msg":"hostevents: feed unavailable","err":"... dial tcp 127.0.0.1:9400: connect: connection refused"
```

Runtime params fall back to the chain, but the host-events feed doesn't.

Fix: add it to the gateway compose file, the same way `deploy/join/docker-compose.versiond.yml` does:

```yaml
environment:
  DEVSHARD_NODE_MANAGER_ADDR: api:${NODE_MANAGER_GRPC_PORT:-9400}
```
</div>

---

> 🔄 **Auto-synced** from [Issue #2481](https://github.com/gonka-ai/gonka/issues/2481) every hour.
