---
title: "#2354 — # Settlement skip for revoked warm keys — review follow-up"
source: https://github.com/gonka-ai/gonka/issues/2354
issue_number: 2354
synced_at: 2026-12-05T18:09:52Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    # Settlement skip for revoked warm keys — review follow-up
    <span class="issues-number">#2354</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/a-kuprin">@a-kuprin</a> opened 2026-12-02 08:04 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-02 08:05 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #a2eeef; color: #24292f; border-color: #a2eeef;">enhancement</span></div>
</div>

<div class="issues-content" markdown="1">
# Settlement skip for revoked warm keys — review follow-up

**Parent PR:** [gonka-ai/gonka#2285](https://github.com/gonka-ai/gonka/pull/2285)
**Branch under review:** `fix/devshard-settlement-skip-revoked-warm-sig`
**Status:** open items from the post-implementation review.

PR #2285 makes `VerifyDevshardSettlement` treat a signature that recovers
to neither the slot address nor a live warm-key grant as missing: it is
skipped, it does not count toward quorum, and verification continues.
Duplicate slots, out-of-range slots, signatures of the wrong length, and
recovery failures still reject the message. The signature list is capped at
twice the escrow's slot count. A failed authz lookup now fails the
transaction so a later submission can read the grant again. An expired grant
is skipped, which the old code never checked.

The review found one remaining hole. It is documented in
`devshard/docs/proxy.md` and left to this follow-up.

| # | Item | Class | Priority | Status |
|---|---|---|---|---|
| F-1 | `CollectSignatures` cancels in-flight fetches at quorum, so the chain skip rarely sees the surplus it depends on | correctness / liveness | **high** | open |

---

## F-1 — the bundle normally has exactly quorum, so skipping one still loses the deposit

**Priority: high.** The chain skip only helps when the submitted bundle
has more than quorum signatures. `CollectSignatures` cancels its fan-out
the moment the collected weight reaches quorum, so the gateway normally
submits exactly 11 signatures for a 16-slot group. Skipping one of them
leaves 10, `VerifyDevshardSettlement` returns `insufficient quorum`, the
gateway resubmits the same 11, and at prune `distributeUnsettledEscrow`
splits the full deposit across the slots. The creator's unspent remainder
is not refunded.

### Where

`devshard/user/session.go:3159` — `CollectSignatures`.

```go
collectCtx, collectCancel := context.WithCancel(ctx)
defer collectCancel()
...
for _, h := range missing {
    wg.Add(1)
    go func(h hostEntry) {
        defer wg.Done()
        for attempt := 0; attempt <= s.signatureCollectMaxRetries; attempt++ {
            if s.hasQuorum(nonce, threshold) {
                return
            }
            if collectCtx.Err() != nil {
                return
            }
            ...
            if s.fetchSignature(fetchCtx, h.idx, nonce, finClients[h.idx]) {
                fetchCancel()
                if s.hasQuorum(nonce, threshold) {
                    collectCancel()   // <-- aborts every other in-flight fetch
                }
                return
            }
            ...
        }
    }(h)
}
```

The 11th signature triggers `collectCancel()`, which aborts the
per-host `fetchCtx` of every other goroutine still running. A host that
was about to return a signature is dropped. The retry ladder is also
short-circuited: the next iteration sees `collectCtx.Err() != nil` and
returns. The stored map therefore holds exactly the 11 signatures that
reached quorum and no others.

### Why it matters

The chain change in #2285 skips a revoked warm-key signature only when the
remaining signatures still meet quorum. With exactly 11 in the bundle
and one revoked, 10 remain. Settlement fails with `insufficient quorum`,
the gateway resubmits the same 11, and the deposit is paid out at
prune. The skip changes the error text; it does not change the outcome.

The hole is the combination of the two: the chain skip needs a surplus
that the gateway cancel throws away.

### Proposed fix

After the collected weight first reaches quorum, let the fetches that have
already started run to completion. Do not start a new retry round. A host
that returns a signature is stored. A host that does not answer hits its
existing per-host timeout. The loop already returns at the top of the next
attempt once quorum is reached; only the attempt that had already started
is allowed to finish.

Sketch:

```go
collectCtx, collectCancel := context.WithCancel(ctx)
defer collectCancel()
quorumReached := atomic.Bool{}
...
for _, h := range missing {
    wg.Add(1)
    go func(h hostEntry) {
        defer wg.Done()
        for attempt := 0; attempt <= s.signatureCollectMaxRetries; attempt++ {
            if quorumReached.Load() {
                return   // no new retry rounds after quorum
            }
            ...
            fetchCtx, fetchCancel := context.WithTimeout(collectCtx, s.signatureCollectHostTimeout)
            // Do NOT derive fetchCtx from a cancellable collectCtx.
            // Use a context that only the per-host timeout cancels.
            if s.fetchSignature(fetchCtx, h.idx, nonce, finClients[h.idx]) {
                fetchCancel()
                if s.hasQuorum(nonce, threshold) {
                    quorumReached.Store(true)
                    // do NOT call collectCancel here
                }
                return
            }
            ...
        }
    }(h)
}
```

The key change is that `collectCancel` is no longer called at quorum. The
per-host fetch contexts keep their own timeout; they are not cancelled by
the shared context. Each goroutine still exits on the next iteration once
`quorumReached` is set, so no new retry round starts. Only the fetches
that were already in flight are allowed to finish.

### What this does not fix

If the revoked signer is one of the 11 and the other hosts never answered,
the bundle is still short and the deposit is still paid out. The drain
only adds the signatures that were already on the wire. A full repair
needs the host to sign again with a key the chain still accepts, which is
operator action when the warm key is the only unlocked key, and an
offline host cannot answer. That is a separate, larger piece of work.

### Cost

About a day in `devshard/user/session.go` and the finalize tests
(`TestFinalize_*`, `TestCollectSignatures_*`). No consensus change: the
chain already accepts a bundle above quorum, the gateway just rarely
builds one. This change makes the gateway build one when it can.

### Acceptance

- A 16-slot group where the 11th signature arrives first and a 12th is in
flight settles with 12 signatures after the fix, and 11 after the old
code.
- A 16-slot group where the 11th signature arrives first and no other host
answers still settles with 11 signatures (unchanged).
- A revoked warm key in the 12th signature is skipped by the chain; the
remaining 11 still settle.
- A revoked warm key in the 11th signature still fails with
  `insufficient quorum` (documented limitation, full repair is separate).

</div>

---

> 🔄 **Auto-synced** from [Issue #2354](https://github.com/gonka-ai/gonka/issues/2354) every hour.
