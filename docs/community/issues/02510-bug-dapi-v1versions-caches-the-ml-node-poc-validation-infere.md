---
title: "#2510 — [BUG] dapi /v1/versions caches the ML node poc_validation_inference flag for 5 minutes"
source: https://github.com/gonka-ai/gonka/issues/2510
issue_number: 2510
synced_at: 2026-12-24T18:56:45Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] dapi /v1/versions caches the ML node poc_validation_inference flag for 5 minutes
    <span class="issues-number">#2510</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-18 23:42 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-18 23:42 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

`GET /v1/versions` on the decentralized API serves one shared cached response for 5 minutes (`versionsCacheTTL` in `decentralized-api/internal/server/public/app_info_handlers.go`). Since #1348 that response carries `mlnodes[].poc_validation_inference`, which gateways read to decide which ML nodes may take inference during PoC validation. With the 5 minute cache, a gateway can act on a flag that is up to about 6 minutes old, while the gateways themselves poll the route every 5 to 15 seconds and treat an answer as stale after 15 to 45 seconds.

## Motivation

The 5 minute TTL came in with the route (#1267), when the response held only version strings that change on an upgrade. #1348 later added the per-node `poc_validation_inference` flag to the same response, and that flag is runtime state: it is taken from the ML node's status and is false when the node is down. The cache was not resized for it.

## Impact

- During epoch PoC validation and cPoC validation, gateways add the weight of nodes reported as `poc_validation_inference=true` back into the participant's usable weight and route inference to them.
- A node that crashed or was stopped keeps being reported as capable until the cached response expires, so the gateway counts its weight and sends that host more inference than its remaining nodes can serve.
- A node that became capable is reported late by the same amount, so the host gets less inference than it could serve.
- The start of validation is not delayed by this: the phase comes from the chain, and the flag only says the node build can serve during it.

## Detailed description

Where the value comes from, on `upgrade-v0.2.18` (bef5b5d06):

- `decentralized-api/internal/server/public/app_info_handlers.go:15` sets `versionsCacheTTL = 5 * time.Minute`. `getVersions` returns the cached response while it is valid; otherwise `getOrGenerateVersionsResponse` rebuilds it under the cache mutex from `cometClient.GetNodeInfo` and `nodeBroker.GetNodes()` (line 99) and copies `nodeResp.State.PoCValidationInference` into each `mlnodes` entry (line 106). The cache is one per dapi process and is shared by every caller.
- `decentralized-api/broker/broker.go:1562` refreshes each ML node's status every 60 seconds (`checkInterval`). That status is where `PoCValidationInference` is set, and a failed status query sets it to false.

So the flag a caller sees is at most 60 s behind the ML node in the broker, plus up to 5 minutes behind the broker in the response cache.

Who polls the route and how often:

| caller | poll interval | answer treated as stale after |
| --- | --- | --- |
| v6 gateway, `devshard/cmd/devshardctl/phase_gate.go` | 5 s (`defaultChainPhasePollInterval`) | 15 s (3 × poll) |
| v7 gateway, `devshard/cmd/gateway/chain/observer.go` on `devshard/v7` (82f90d964) | 15 s (`DefaultVersionsPollInterval`, `GATEWAY_CHAIN_VERSIONS_POLL_INTERVAL_SECONDS`) | 45 s (3 × poll) |

Each gateway polls every candidate host. On the host side, `proxy/entrypoint.sh` sends `/v1/versions` to the dapi under the `api_zone` limit (`GONKA_API_RATE_LIMIT_RPM`, 10 requests per minute per IP by default, with a burst).

Both gateways already expire their own copy within 45 seconds, but the dapi hands them the same cached object for 5 minutes, so their staleness bound does not hold.

Proposed change: lower `versionsCacheTTL` from 5 minutes to 15 seconds.

- 15 s is the v7 gateway's poll interval and the v6 gateway's staleness bound, so each poll from a v7 gateway can see a fresh flag and a v6 gateway never reads a response older than its own expiry.
- The cache still bounds the work: however many gateways poll, a dapi rebuilds the response at most 4 times a minute, and a rebuild is one local CometBFT `GetNodeInfo` call plus one broker `GetNodes` command, both in process.
- The flag then trails the ML node by at most about 75 s (the 60 s broker scan plus 15 s). The broker interval is left as is; changing it affects every node status consumer and is a separate decision.

The same code is on `main` (92cde294f).

Related, not duplicates: #2082 (gateway polling vs the per-IP limit on hosts), #2161 (versions polling ported to the v7 gateway), #2026 (concurrent versions polling in devshardctl).

</div>

---

> 🔄 **Auto-synced** from [Issue #2510](https://github.com/gonka-ai/gonka/issues/2510) every hour.
