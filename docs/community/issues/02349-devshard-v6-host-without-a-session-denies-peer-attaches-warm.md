---
title: "#2349 — devshard v6: host without a session denies peer attaches (warm key checked against cold slot list); peers retry until session pruning (up to ~3 days on mainnet)"
source: https://github.com/gonka-ai/gonka/issues/2349
issue_number: 2349
synced_at: 2026-12-02T13:57:55Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    devshard v6: host without a session denies peer attaches (warm key checked against cold slot list); peers retry until session pruning (up to ~3 days on mainnet)
    <span class="issues-number">#2349</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/maria-mitina">@maria-mitina</a> opened 2026-12-01 11:56 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-01 13:25 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span> <span class="issues-label" style="background-color: #d3d3d3; color: #24292f; border-color: #d3d3d3;">devshards</span></div>
</div>

<div class="issues-content" markdown="1">
**Version:** devshard `v6.0.0` (tag `devshard/v6.0.0`). Observed on testnet1 (`gonka-testnet`). Mainnet approves the same `v6` build (sha256 `531eb433…722e2`).

## Summary

A host that has **no local session** for an escrow denies every peer `Attach` on that escrow's door with `permission_denied: peer is not a known participant`, from the first attempt and in any epoch:

- **Main cause:** without a session, the host checks the attach signer's **warm** address against the escrow's **cold** creator and slot addresses. They never match.
- **Second cause, same path:** once the escrow's epoch is older than current−1, the closed attach door is also reported as `permission_denied`.
- **Client side:** `permission_denied` is not treated as a dead door, so the calling peers keep retrying the same door about every 4 s until they prune their session for that escrow, or until the escrow is settled.

## Impact on mainnet (24 h epochs)

- **Duration:** up to **~3 epochs ≈ 72 h** per affected escrow, from the first attach, until the calling peers prune the escrow's epoch — or until the escrow is settled, whichever is first.
- **Settlement ends it:** for a settled escrow the no-session path answers "escrow settled", which the client treats as a dead door. Unsettled escrows therefore make the loop last much longer.
- **Volume:** ~15 attempts per minute per calling peer, so **~21,600 rejected attaches per peer per day**. With up to 15 other slot holders in a 16-slot group, that is **up to ~300k rejected attaches per day** on one host, per affected escrow, adding up over several escrows.
- **Rate budget:** the rejecting host spends its attach budget on these calls and bans the callers (`devshard_peer_rpc_attach_banned_total{reason="other"}` / `zone="attach_floor"`). Not verified yet whether this can delay legitimate attaches from the same peers over a full day; this is the main risk to check.
- **Finalize:** the host without a session stays out of that escrow's peer traffic, including finalize catch-up, so its signature is missing from settlement.
- **Logs:** one WARN per attempt on each calling peer.
- Live traffic on escrows where the host has a session is not affected (door `22` → 200).

**Trigger:** any slot host that cannot get a session for an escrow its peers are using — network fault (here an MTU blackhole on a VPS/WireGuard path), restart, outage. Over a 24 h epoch the chance of this is much higher than on short testnet epochs.

## How it showed up (testnet1, epoch ≈ 25 min)

1. A slot host (host E, behind a VPS/WireGuard path) had an MTU blackhole: inbound packets above ~1.3 KB were dropped, so gateway requests, gossip and sync to E never arrived. E had **no session for any of escrows 15–21**; hosts A and B had sessions for all of them.
2. A and B each keep one `PeerConn` per peer with one door at a time; toward E they used escrow 15 as the door. Any of 15–21 would have looped the same way.
3. Every attach from A and B to E on door 15 was rejected, starting at 10:04 UTC while epoch 490 (escrow 15's epoch) was still current:
   - Caller side: `peer rpc attach failed host=<host E address> error="permission_denied: peer is not a known participant"` — ~400–460 per caller, about one every 4 s.
   - Rejecting side (E, nginx access log): `POST /devshard/v6/sessions/15/rpc/devshard.transport.v1.PeerAuthService/Attach` → **403** 700 times in 10 min; door `_` → 200, door `22` → 200 (E had a session for 22).
   - E metrics: `devshard_peer_rpc_attach_total{result="permission_denied"} 3127`.
4. Session index: E had a session only for escrow 22; A had sessions for 15–22.
5. Escrow 15 was never settled (its gateway was removed), so its door was never closed by settlement. Denials ran from 10:04 to ~11:20 UTC (epochs 490 → 493, ~75 min) and stopped only when A and B pruned their epoch-490 sessions. On mainnet the same sequence takes up to ~3 days.

## Root cause (code, v6.0.0)

Main cause — warm key checked against cold addresses in the no-session path:

- `cmd/devshardd/app.go`: the peer signer is the api account key (`payloadSigner`, the warm / ML-ops key).
- `transport/peerconn.go` `newAttachRequest`: `PeerAddress = p.cfg.Signer.Address()` — the warm address.
- `transport/rpcserver/auth.go` `Attach`: `checkAllow(ctx, recovered)` — tests the address recovered from the signature, i.e. the warm address.
- `cmd/devshardd/session/manager.go` `allowRPCPeer`:
  - with a session: `srv.AllowsSender(addr)` accepts the session user, a group member, **or a verified warm key of a group member** (`isWarmKeySender`) — peers get in;
  - without a session: roster path → `escrowLookupEligible(escrow, nil, addr)` compares `addr` only with `CreatorAddress` and `Slots` (cold participant addresses) — a warm address never matches, so it returns `false` → `permission_denied`.

Second cause — closed door:

- Same no-session path: when `attachDoorOpen(escrow.EpochID)` is false (epoch older than current−1), it returns `false, nil` → `permission_denied`.

Client side:

- `transport/rpcserver/auth.go` `checkAllow`: `!allowed` becomes `connect.CodePermissionDenied`.
- `transport/peerconn_door.go` `isDeadDoorError`: a door is killed only for `CodeFailedPrecondition` with `DevshardErrorEscrowNotFound`/`EscrowSettled`, or "escrow is not open"/"escrow settled" in the message. `permission_denied` does not match, so `PeerConn.loop` keeps calling `attach()` with backoff on the same door.

## Suggested fix

1. **No-session path:** resolve the recovered warm key to its participant (the same check `isWarmKeySender` does) before `escrowLookupEligible`, so a slot host's warm key is admitted with or without a local session.
2. **Closed door:** when the epoch is out of the attach window, return `FailedPrecondition` with the `escrow is not open` marker instead of `permission_denied`, so callers kill that door immediately. Keep `permission_denied` for a peer that genuinely is not creator or slot.
3. **Client (defence in depth):** cap consecutive `permission_denied` on one door (for example, kill it after N in a row), so a misclassified rejection cannot loop until session pruning.

## Repro

1. Create an escrow and serve traffic so that at least two slot hosts create sessions while one slot host H never gets a session (for example, block H's inbound path during the test).
2. Denials start right away: on the other slot hosts, `peer rpc attach failed ... permission_denied` toward H repeats about every 4 s; on H, `/sessions/<escrow>/rpc/…/Attach` returns 403.
3. Leave the escrow unsettled to see the full duration (until the calling peers prune the escrow's epoch, ~3 epochs). Settle it to see the loop end.
4. Expected: H admits a slot host's warm key without a session; a door that is really closed is retired by the caller after the first response.

</div>

---

> 🔄 **Auto-synced** from [Issue #2349](https://github.com/gonka-ai/gonka/issues/2349) every hour.
