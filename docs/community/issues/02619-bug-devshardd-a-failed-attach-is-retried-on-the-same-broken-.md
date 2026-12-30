---
title: "#2619 — [BUG] devshardd: a failed Attach is retried on the same broken connection for hours"
source: https://github.com/gonka-ai/gonka/issues/2619
issue_number: 2619
synced_at: 2026-12-30T23:46:21Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] devshardd: a failed Attach is retried on the same broken connection for hours
    <span class="issues-number">#2619</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/yaUrich">@yaUrich</a> opened 2026-12-28 09:45 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-28 09:45 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

After a failed `Attach`, `devshardd` tries again over the same TCP connection. If that connection only returns errors, the peer stays without a session, although it accepts new connections. Each validation that needs the peer's data then ends as a vote against it.

I track this and the check of the fix on DevNet in paranjko/external-test-lab#440.

## Motivation

A short network loss is enough to leave such a connection. The network is back and the peer works, but a validator goes on voting against it.

## Impact

- Who is affected: a host behind a proxy that keeps a refused connection open, and the validators that check it.
- Is the effect network-wide or limited: limited to the two hosts that share the connection.
- Likelihood: intermittent, after a network loss.
- Affected components: `devshardd` (`PeerConn` Attach over HTTP/1.1).

## Detailed description

Setup: Community DevNet, `devshardd` `v6.1.0-rc3`, Caddy 2.11.7 in front of the peer. The network between the two hosts was failing on 26.12.2026 until about 21:16 UTC.

- From 21:17 to 04:39 UTC, the end of my log, all 7041 attempts got `499`. Only one TCP connection to the peer was open, with 7051 data segments received on it.
- In that time the validator cast 966 votes against the peer with `peer rpc session not ready`.
- The chain counted 164, 136 and 182 invalid answers of the peer in epochs 733 to 735. In the five epochs before, it was 2 to 10.

```text
21:17:11.717 peer rpc attach failed  error="unknown: 499 status code 499"
21:17:40.756 validation voting false: executor payload unavailable  cause="executor payload fault: peer rpc session not ready: context deadline exceeded"
```

Where it comes from, in `devshard/v7`:

- After a failed `Attach` the loop only clears the token, waits and tries again ([`peerconn.go` L620-L631](https://github.com/gonka-ai/gonka/blob/002820250fd45c3718f15c243143182ab6664eae/devshard/transport/peerconn.go#L620-L631)).
- The pause is 5 s at most ([L30](https://github.com/gonka-ai/gonka/blob/002820250fd45c3718f15c243143182ab6664eae/devshard/transport/peerconn.go#L30)), so the connection never reaches its idle timeout of 120 s ([L383](https://github.com/gonka-ai/gonka/blob/002820250fd45c3718f15c243143182ab6664eae/devshard/transport/peerconn.go#L383)).
- Idle connections are closed only when the `PeerConn` itself closes ([L1540](https://github.com/gonka-ai/gonka/blob/002820250fd45c3718f15c243143182ab6664eae/devshard/transport/peerconn.go#L1540)).

How to reproduce: [this test](https://github.com/paranjko/external-test-lab/tree/main/testing/devshard-stuck-connection) runs inside the `gonka-ai/gonka` tree and needs no DevNet. A case passes when the session is up within 17 s.

| `devshardd` | Proxy in front of the peer | Result |
|---|---|---|
| `devshard/v7` at `002820250` | stub, answers `499` on the first connection and keeps it open | FAIL, one connection |
| `v6.1.0-rc3` | same stub | FAIL, one connection |
| `devshard/v7` at `002820250` | same stub, closes the refused connection | PASS |
| `devshard/v7` at `002820250` | Caddy 2.11.7, one request body stalls | FAIL, `499` on every attempt after the stall |
| `devshard/v7` at `002820250` | Caddy 2.11.9, same stall | PASS |

Possible fix: call `p.http.CloseIdleConnections()` after a failed `Attach`. It closes only the HTTP/1.1 connections of this peer, not the shared HTTP/2 pool. With it, all cases pass on `devshard/v7`. I did not test a broken HTTP/2 connection.

Related:

- #2029 and #2616 cover a peer that changed its address. Here the address stays the same.
- #2545 is another reason why a peer stays without a session after a network loss.

</div>

---

> 🔄 **Auto-synced** from [Issue #2619](https://github.com/gonka-ai/gonka/issues/2619) every hour.
