---
title: "#2355 — # Host-proposed tx bounds — review follow-up"
source: https://github.com/gonka-ai/gonka/issues/2355
issue_number: 2355
synced_at: 2026-12-12T11:14:19Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    # Host-proposed tx bounds — review follow-up
    <span class="issues-number">#2355</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/a-kuprin">@a-kuprin</a> opened 2026-12-02 08:12 UTC</span>
    <span class="issues-meta-item">1 comment</span>
    <span class="issues-meta-item">Updated 2026-12-04 02:22 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
# Host-proposed tx bounds — review follow-up

**Parent PR:** [gonka-ai/gonka#2289](https://github.com/gonka-ai/gonka/pull/2289)
**Branch under review:** `fix/devshard-host-tx-size-bounds`
**Status:** open design items from the post-implementation review.

PR #2289 adds size and canonicalization bounds to transactions the gateway
accepts from hosts and to the diffs and catch-up requests built from them.
The inline SSE/JSON/RPC response paths now run a raw precheck
(`hostMempoolCountExceedsLimit` + `validHostMempoolTxWire`) before
`proto.Unmarshal`, capping the count at `maxHostMempoolTxs` (65536) and
admitting only single length-delimited fields numbered 2, 3, 5, 6, or 11
— the five types `hostMayProposeTx` admits, none of which has a repeated
or nested message field, so the decoded size stays within count × 2 KiB.
The dangerous repeated-vote types (`timeout_inference=4`,
`error_miss=14`) are excluded, closing the empty-votes amplification the
reviewers measured. The diff budget now charges `proto.Size` for every
kept transaction, and the `s.sm == nil` bypass is gone.

The review found two items that are design decisions rather than quick
fixes. They are documented here and left to this follow-up.

| # | Item | Class | Priority | Status |
|---|---|---|---|---|
| F-1 | `decodeQueriedMempool` is a weaker, inconsistent path that bypasses `validHostMempoolTxWire` | DoS surface / consistency | **medium** | open |
| F-2 | Post-decode canonicalization is still O(mempool) on the oversized path | performance | **low** | open |

---

## F-1 — `GetMempool` decodes with a looser bound than the inline paths

**Priority: medium.** The `GetMempool` REST and RPC paths decode the
host's mempool through `decodeQueriedMempool`
(`devshard/transport/host_mempool.go`), which is deliberately different
from `decodeHostMempool` used by the inline SSE/JSON/RPC response paths:

- `decodeQueriedMempool` calls `chargeMempoolMessages` with a budget of
  `2 * maxHostMempoolTxs = 131072` **nested message fields**, then
  `DevshardTxsFromBytes`, which uses plain `proto.Unmarshal` (no
  `DiscardUnknown`).
- It accepts **any** top-level field number, including
  `timeout_inference=4` and `error_miss=14`, the repeated-vote types the
  inline path rejects at the wire.
- Unknown fields are retained, not discarded.

This is intentional: `GetMempool` pulls a host's full mempool, which
legitimately holds timeout/error-miss txs the host accepted from other
peers. The gateway filters them later in `addPendingFromHostLocked` →
`hostMayProposeTx`. The bound is "131072 nested messages," and a
`MsgTimeoutInference` with N empty votes counts N against that budget
while allocating N `*TimeoutVote` structs plus a slice of N pointers.

### Where

`devshard/transport/host_mempool.go` — `decodeQueriedMempool`,
`chargeMempoolMessages`. `devshard/transport/client.go` —
`HTTPClient.GetMempool`. `devshard/transport/rpcclient.go` —
`RPCClient.GetMempool`.

### Why it matters

The asymmetry between the inline path (strict: 2 KiB/entry, 5 field
numbers, `DiscardUnknown`) and the query path (loose: 131072 nested
messages, any field, unknown fields retained) is not documented and is a
future trap. The 16 MiB response cap (`MaxJSONResponseBytes`) bounds the
wire, and the 131072 nested-message budget caps the decoded message
count, so the path is bounded — but to a different standard than the
inline path, and a `MsgTimeoutInference` with many empty votes still
allocates one Go struct per vote before the budget rejects it. An
attacker host controlling a `GetMempool` response can force the gateway
to allocate up to ~131072 small structs per query, which is acceptable
today but fragile.

### Proposed fix

Unify the two decoders behind one contract:

1. Run `validHostMempoolTxWire` for the user-proposed types (fields 2, 3,
   5, 6, 11). These have no repeated message fields, so the decoded size
   is bounded by wire size ≤ 2 KiB × count.
2. For the recovery types (`timeout_inference`, `error_miss`), add a
   dedicated, explicitly-bounded decoder that caps the **vote count per
   entry** (not just the total nested-message count) and uses
   `UnmarshalHostTx` so unknown fields are discarded. The vote count is
   the amplification vector; a per-entry vote cap turns the
   `2 * maxHostMempoolTxs` global budget into a tight bound.
3. Document why `GetMempool` admits recovery types at all (the host holds
   them on behalf of peers) and why the inline response paths do not.

The result is one mental model for "what a host mempool entry may
contain" with two admission lists (user-proposed vs recovery), instead
of two decoders with different strength.

### What this does not fix

A host that lies about its mempool can still send up to 65536 entries
within the 16 MiB response cap. The fix tightens the per-entry decoded
size, not the entry count; the entry count is already capped at
`maxHostMempoolTxs`.

### Cost

About a day in `devshard/transport/host_mempool.go` and the
`host_tx_decode_test.go` / `peerconn_attach_test.go` tests. No consensus
change, no wire change — the gateway's own decode is the only thing
that moves.

### Acceptance

- A `GetMempool` response with 65536 `timeout_inference` entries, each
  with 1020 empty votes, is rejected (or trimmed to the per-entry vote
  cap) without allocating hundreds of megabytes.
- A `GetMempool` response with 65536 small `validation` entries decodes
  to the same size as before the fix.
- The inline SSE/JSON/RPC response paths are unchanged.

---

## F-2 — canonicalize-then-drop is still O(mempool) on the oversized path

**Priority: low.** The precheck added by #2289 makes the oversized case
cheap to *reject* at the proto layer: `validHostMempoolTxWire` runs before
`UnmarshalHostTx`, so a mempool full of oversized or wrong-field entries
is skipped without a proto decode. But the post-decode path still pays
O(mempool) on the oversized case:

- `UnmarshalHostTx` decodes every admitted entry (with
  `DiscardUnknown`, but still allocates the message tree).
- `admissibleHostMempool(resp)` is now called at the top of
  `processResponseWithSyncCap` (`devshard/user/session.go`), and it
  canonicalizes (clones and strips unknown fields) every entry that has
  unknown fields.
- `addPendingFromHostLocked` canonicalizes again via `canonicalHostTx`
  before the size check.

For a mempool that the precheck admits but the per-tx size filter later
rejects, the gateway decodes and canonicalizes the entries before
throwing them away.

### Where

`devshard/user/session.go` — `processResponseWithSyncCap`,
`addPendingFromHostLocked`. `devshard/user/host_tx_bounds.go` —
`admissibleHostMempool`, `canonicalHostTx`.

### Why it matters

It does not, much. The precheck already bounds the worst case: the
admitted field types have no repeated message fields, so the decoded size
is bounded by wire size ≤ 2 KiB × count, and the count is capped at
65536. The post-decode canonicalization is O(65536 × 2 KiB) = O(128 MiB)
in the worst case, which is the same order as the decode itself. The
oversized case is now "expensive but bounded" rather than "unbounded."

The remaining cost is double work: decode + canonicalize on entries that
the per-tx size filter then drops. For an honest host this is zero (the
entries fit). For a misbehaving host it is the cost of the decode, paid
twice.

### Proposed fix

Move the per-tx size check into `validHostMempoolTxWire` (it already
checks `len(raw) > types.MaxHostTxBytes` on the raw bytes, which is the
same bound `addPendingFromHostLocked` applies after decode). Then drop
`admissibleHostMempool` from `processResponseWithSyncCap` — the inline
decode already canonicalizes via `UnmarshalHostTx`, and the per-tx size
check is already enforced at the wire. The only remaining job of
`admissibleHostMempool` is to filter `hostMayProposeTx`, which
`addPendingFromHostLocked` already does.

Sketch:

```go
// In processResponseWithSyncCap: drop the admissibleHostMempool call.
// The inline decode (decodeHostMempool) already:
//   - rejects entries over MaxHostTxBytes at the wire
//   - admits only fields 2, 3, 5, 6, 11
//   - decodes with DiscardUnknown (canonical)
// addPendingFromHostLocked still applies hostMayProposeTx and the
// per-tx size check (defense in depth).
```

The result is one canonicalization (the decode) instead of two (decode
+ `admissibleHostMempool`), and the oversized case is rejected at the
wire before any proto allocation.

### What this does not fix

The decode itself is still O(mempool). The precheck bounds it; this fix
removes the second pass.

### Cost

Half a day in `devshard/user/session.go` and the `host_tx_bounds_test.go`
tests. The `admissibleHostMempool` function is still used by callers that
already hold a `*DevshardTx` (the reviewer asked to keep it for that
case), so it is not deleted, only removed from the
`processResponseWithSyncCap` path.

### Acceptance

- A host response with 65536 small valid entries is decoded once, not
  twice (measured by allocation profile).
- A host response with oversized entries rejects them at the wire,
  before `UnmarshalHostTx`.
- The `admissibleHostMempool` callers that pass a pre-decoded
  `*DevshardTx` are unchanged.

</div>

---

## 💬 Comments (1)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tesselworksHQ">@tesselworksHQ</a></span>
    <span class="issues-meta-item">commented 2026-12-04 02:22 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>A note on F-1, from Tessel Works: on <code>devshard/v7</code> at <code>01d607a6</code> it looks already closed by #2348 / #2289 (both merged 12-02). <code>decodeQueriedMempool</code> / <code>chargeMempoolMessages</code> are gone; both <code>GetMempool</code> paths (HTTP and RPC) now go through <code>readMempoolPages</code> -&gt; <code>DevshardTxsFromBytes</code>, which:</p>
<ul>
<li>runs <code>types.CheckDevshardTx</code> on every entry before any <code>proto.Unmarshal</code>; <code>countEntry</code> caps <code>votes</code> per <code>MsgTimeoutInference</code> / <code>MsgErrorMiss</code> (and <code>sync_vector</code> per heartbeat) at <code>MaxGroupSize</code> = 128, which is the per-entry vote cap proposed above;</li>
<li>decodes with <code>types.UnmarshalHostTx</code> (<code>DiscardUnknown</code>);</li>
<li>takes at most <code>MaxTxListSize</code> = 128 entries per page, and 32 MiB per snapshot.</li>
</ul>
<p>I checked the acceptance case with a small test in <code>devshard/types</code> (Go 1.25.14, local): a <code>timeout_inference</code> entry with 1020 empty votes (2045 bytes, so just under the 2 KiB entry cap) gets <code>ErrDecodeLimit</code> from the preflight, and so does 129 votes; 128 still passes.</p>
<pre><code class="language-go">func TestTW2355_PreflightVoteCap(t *testing.T) {
    if err := CheckDevshardTx(tw2355Timeout(t, MaxGroupSize)); err != nil { t.Fatal(err) }
    if err := CheckDevshardTx(tw2355Timeout(t, 1020)); !errors.Is(err, ErrDecodeLimit) { t.Fatal(err) }
    if err := CheckDevshardTx(tw2355Timeout(t, MaxGroupSize+1)); !errors.Is(err, ErrDecodeLimit) { t.Fatal(err) }
}
// tw2355Timeout marshals DevshardTx{TimeoutInference{InferenceId: 1, Votes: n x &amp;TimeoutVote{}}}
</code></pre>
<p>F-2 still applies on this head: <code>processResponseWithSyncCap</code> (<code>devshard/user/session.go:1232</code>) still calls <code>admissibleHostMempool</code> on every response. So this issue could be narrowed to F-2.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2355](https://github.com/gonka-ai/gonka/issues/2355) every hour.
