---
title: "#1986 — devshard: store I/O under the per-escrow Session.mu serialises all requests of an escrow under load"
source: https://github.com/gonka-ai/gonka/issues/1986
issue_number: 1986
synced_at: 2026-12-31T06:49:36Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    devshard: store I/O under the per-escrow Session.mu serialises all requests of an escrow under load
    <span class="issues-number">#1986</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-10-12 22:21 UTC</span>
    <span class="issues-meta-item">2 comments</span>
    <span class="issues-meta-item">Updated 2026-12-31 06:27 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
`Session.mu` (`devshard/user/session.go:240`) is one lock per escrow session, and the gateway runs one session per escrow, so it serialises every request on that escrow. Durable store I/O runs while it is held:

- `ProcessResponse` writes `store.AddSignature` once per validator slot (`session.go:964-968`).
- `PrepareInferenceFn` persists the diff through `persistDiffRetryLocked` → `storage.AppendDiffWithRetry`, with backoff retries, under the lock (`session.go:1319-1332`). This one is deliberate: releasing the lock during backoff would let a concurrent compose sign the same next nonce.
- For a host that lags more than the in-memory diff suffix, `diffRangeLocked` (`:685`) and `postStateRootForNonce` (`:870`) read diffs from the store under the lock.

Under load every lock hold carries a store round trip, so lock wait grows with request rate and with each speculative secondary attempt, which adds another `PrepareInferenceFn`. It shows up as growing session-mutex wait in the long-escrow 32 rps load scenario.

Proposal: keep `AppendDiff` under the lock, since it guards against a diff fork. Move `AddSignature` out of it: update `s.signatures` under the lock and persist the signature after unlock or through an ordered background writer. A failed signature write is already only logged (`failed to persist signature`), so durability semantics do not change. Optionally, read the lagging-host diff range outside the lock and re-check the cursor under it.

To verify: compare gateway mutex profiles from `devshard/testenv/loadtest` `long-escrow-32rps-8m` before and after.

</div>

---

## 💬 Comments (2)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/kaileido">@kaileido</a></span>
    <span class="issues-meta-item">commented 2026-12-29 08:05 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>We measured the wait on this lock on <code>devshard/v7</code> at eca316c49. It is still there under load, although the first bullet is already fixed on that branch: <code>persistSignatureLocked</code> (<code>devshard/user/session.go:1127</code>) hands signatures to a background writer. On <code>main</code> and <code>upgrade-v0.2.18</code> <code>ProcessResponse</code> still calls <code>store.AddSignature</code> under the lock (<code>session.go:1162</code>).</p>
<p>Time from the start of scheduling to a prepared nonce in the gateway, which includes the wait for the lock:</p>
<table>
<thead>
<tr>
<th>prompt</th>
<th>concurrent requests</th>
<th>p50 / p99</th>
<th>requests</th>
</tr>
</thead>
<tbody>
<tr>
<td>1k tokens</td>
<td>1</td>
<td>3.7 / 6.6 ms</td>
<td>30</td>
</tr>
<tr>
<td>1k tokens</td>
<td>64</td>
<td>8.8 / 160 ms</td>
<td>384</td>
</tr>
<tr>
<td>100k tokens</td>
<td>64</td>
<td>134 / 1207 ms</td>
<td>128</td>
</tr>
<tr>
<td>1k tokens</td>
<td>512</td>
<td>332 / 3661 ms</td>
<td>1534</td>
</tr>
</tbody>
</table>
<p>Two repeats of the second row gave 7.6 / 175 ms and 27 / 199 ms.</p>
<p>Who holds the lock: in the gateway's mutex profile taken with 1k prompts, <code>Session.ProcessResponse</code> accounts for 56% of the delay and <code>Session.PrepareInferenceFn</code> for 21%. So on v7 most of the wait is now behind <code>ProcessResponse</code>, even without the signature write. We did not break down what takes the time inside it; checking the state root and recovering the signature both run there under the lock (<code>session.go:1344</code> and <code>:1357</code>).</p>
<p>One more thing under the same lock: <code>PrepareInferenceFn</code> parses and hashes the whole prompt after it takes the lock (<code>InspectPromptCommitment</code> at <code>session.go:2122</code>, lock at <code>:2094</code>). With one request at a time this stage takes 15.5 ms at 100k tokens and 3.7 ms at 1k. We assume the hashing is most of the difference; it was not timed on its own. If the hash were computed before the lock, a large prompt would no longer hold up the other requests of the escrow.</p>
<p>Setup: the <code>local-test-net</code> compose stack on one GPU server with 12 vCPU, two participants, one gateway, one escrow at a time, Qwen2.5-7B-Instruct-AWQ on vLLM 0.25.1. Load limits in the stack were opened for these runs, so that they measure the lock and not admission.</p>
<p>Not measured: any fix, more than one escrow at a time (which should spread the load), and the <code>long-escrow-32rps-8m</code> scenario from the description. A fix for the gateway that runs v7 should go to <code>devshard/v7</code>. #2184 is open there and covers the store read for lagging hosts.</p>
<p>I am working on the prompt hash part for the v7 gateway (tracked in #2633) and will open a pull request with before and after measurements. If you already have this in progress, tell me and I will leave it to you.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/a-kuprin">@a-kuprin</a></span>
    <span class="issues-meta-item">commented 2026-12-31 06:27 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Related but separate from this issue: PR https://github.com/gonka-ai/gonka/pull/2653 is in progress on another contributor to the same <code>PrepareInferenceFn</code> session-lock hold — the deferred stamp-time scanner holding <code>sm.mu</code> (state-machine lock) while <code>PrepareInferenceFn</code> waits for it under <code>s.mu</code>. It does not touch the <code>Session.mu</code> store I/O, signature persistence, or prompt-hashing work described here; those remain in this issue's scope.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #1986](https://github.com/gonka-ai/gonka/issues/1986) every hour.
