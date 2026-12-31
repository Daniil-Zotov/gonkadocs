---
title: "#2627 — [BUG] dapi evicts ML node locks after 20 minutes while a stream may run for 32"
source: https://github.com/gonka-ai/gonka/issues/2627
issue_number: 2627
synced_at: 2026-12-31T21:57:25Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] dapi evicts ML node locks after 20 minutes while a stream may run for 32
    <span class="issues-number">#2627</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/Code7unner">@Code7unner</a> opened 2026-12-28 18:05 UTC</span>
    <span class="issues-meta-item">2 comments</span>
    <span class="issues-meta-item">Updated 2026-12-30 08:53 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

dapi drops an ML node lock when it is older than `node_manager_lock_ttl_seconds`, 1200 s by default. devshardd may keep an inference running for the execution timeout, 32 minutes by default. With #2575 the lock is held until the stream ends, so a stream longer than 20 minutes loses its lock while the node is still generating, and dapi can give the slot to another request.

#2575 and #2213 are not merged yet, so for inferences this starts to matter when one of them ships.

## Motivation

Until #2575 the lock of an inference was released at the response headers, so the TTL was only a safety net for a devshardd that never released. (Validation replays already hold the lock until the whole answer is read.) With #2575 (v7) and #2213 (v6) the TTL also limits normal streams. @Ryanchen911 [suggested](https://github.com/gonka-ai/gonka/pull/2575#issuecomment-8024953139) tracking it separately from that PR. Related: #2180.

## Impact

- Who is affected: hosts whose ML nodes can generate one answer for longer than 20 minutes.
- Network-wide or limited: limited to the ML nodes that serve such streams.
- Likelihood: edge case. The gateway caps an answer at 4096 output tokens by default, so passing 20 minutes takes less than about 3.4 tokens per second, a raised cap, or a node that hangs with the connection open. I have no measurement of how often it happens.
- Affected components: `decentralized-api` (broker), `deploy/join`.

The v7 gateway also cancels its attempt after 20 minutes, but that does not stop the host. `Host.ExecutionContext` is detached from the client, and devshardd reads the ML node stream to the end.

What happens to one long stream:

- the node can run more than `max_concurrent` streams, one extra per evicted lock. With the default 20 and 32 minutes that is at most about twice `max_concurrent`;
- the release at the end of the stream gets `NotFound`, and devshardd counts it as `ReasonReleaseErr`;
- dapi logs `Node failed` with `lock TTL expired`, although the node may be healthy.

## Detailed description

- `evictExpiredLocks` in `decentralized-api/broker/node_lock.go` runs on the 30 s reconciler timer and compares the age of the lock with the TTL. It does not know whether the request is still running, and devshardd cannot extend the lock.
- The TTL is 1200 s in two places: the fallback in `evictExpiredLocks` and `NODE_MANAGER_LOCK_TTL_SECONDS` in `deploy/join/docker-compose.yml`. Both are the same on `upgrade-v0.2.18`.
- `Host.ExecutionContext` in `devshard/host/host.go` allows an execution to run for `ExecutionTimeout`, and `DefaultExecutionTimeoutSeconds` in `devshard/types/config.go` is `32 * 60`.

Reproduction on the real broker, at `b718c5e8` (#2575 on top of `devshard/v7`): one node with `MaxConcurrent: 1`, one lock taken and never released, its `createdAt` moved into the past, then `evictExpiredLocks` called directly.

| Age of the lock | Second `AcquireMLNode` | Release of the first lock |
|---|---|---|
| 19 min | `ErrNoNodesAvailable` | |
| 21 min | granted | `ErrLockNotFound` |

I did not reproduce it with a real ML node or a real 20 minute stream.

<details>
<summary>Test, for <code>decentralized-api/broker/</code></summary>

```go
package broker

import (
	"context"
	"testing"
	"time"

	"decentralized-api/apiconfig"

	"github.com/stretchr/testify/require"
)

// Test flow:
//  1. A node with MaxConcurrent=1 grants its only lock to a stream.
//  2. The stream is still running when its lock is 21 minutes old, and the reconciler evicts it.
//  3. The broker grants a second lock on the same node, and the first stream's release gets ErrLockNotFound.
func TestLockTTLAdmitsSecondStreamWhileFirstRuns(t *testing.T) {
	b := NewTestBroker()
	registerNodeAndSetInferenceStatus(t, b, apiconfig.InferenceNodeConfig{
		Id: "node1", Host: "localhost", InferencePort: 8080, InferenceSegment: "/v1", PoCPort: 8081,
		Models: map[string]apiconfig.ModelConfig{"model1": {}}, MaxConcurrent: 1,
	})
	first, _, _, err := b.AcquireMLNode(context.Background(), "model1", nil)
	require.NoError(t, err)
	_, _, _, err = b.AcquireMLNode(context.Background(), "model1", nil)
	require.ErrorIs(t, err, ErrNoNodesAvailable, "the node is full")

	age := func(d time.Duration) {
		b.lockMapMu.Lock()
		defer b.lockMapMu.Unlock()
		entry := b.lockMap[first]
		entry.createdAt = time.Now().Add(-d)
		b.lockMap[first] = entry
	}
	age(19 * time.Minute)
	b.evictExpiredLocks()
	_, _, _, err = b.AcquireMLNode(context.Background(), "model1", nil)
	require.ErrorIs(t, err, ErrNoNodesAvailable, "still full at 19 minutes")

	age(21 * time.Minute)
	b.evictExpiredLocks()
	require.Eventually(t, func() bool {
		_, _, _, err = b.AcquireMLNode(context.Background(), "model1", nil)
		return err == nil
	}, 2*time.Second, 10*time.Millisecond)
	t.Log("RESULT second lock granted while the first stream still runs")
	_, err = b.ReleaseMLNode(first, InferenceSuccess{})
	t.Logf("RESULT release of the first stream: %v", err)
	require.ErrorIs(t, err, ErrLockNotFound)
}
```

</details>

## Possible fix

Keep the TTL above the execution timeout: in `evictExpiredLocks`, use `max(configured TTL, max(ExecutionTimeout, 32 min) + margin)`. dapi already caches `ExecutionTimeout` from the chain params, so this needs no proto change. The 32 minute floor covers the time before the first params sync, when the cached value is 0. It also covers escrows created before the param was lowered, because each escrow keeps the value it was created with.

Raising only the default in the code is not enough, because `deploy/join/docker-compose.yml` passes 1200 explicitly.

The costs:

- if devshardd crashes, the locks of all its running streams stay for about 33 minutes instead of 20. The [review of #945](https://github.com/gonka-ai/gonka/pull/945#issuecomment-4195323868) already called 20 minutes long for this case;
- a configured TTL below the execution timeout would no longer have an effect.

A lock that devshardd renews while the stream runs would avoid the first cost, but it needs a new NodeManager RPC and support for older devshardd versions.

Workaround until then: set `NODE_MANAGER_LOCK_TTL_SECONDS` above the execution timeout, for example 1980.

I can open a PR against `upgrade-v0.2.18`, where other dapi fixes go, if the approach is fine.

</div>

---

## 💬 Comments (2)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Ryanchen911">@Ryanchen911</a></span>
    <span class="issues-meta-item">commented 2026-12-30 07:28 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@Code7unner I’m in favor of keeping this separate from #2575 and #2213. The floor in #2628 also covers existing installs that still pass 1200 explicitly. The broker TTL and eviction tests passed 10 runs locally. One small suggestion: log the effective TTL when it overrides the configured value, so operators know how long a stale lock will stick around after a crash.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Code7unner">@Code7unner</a></span>
    <span class="issues-meta-item">commented 2026-12-30 08:53 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Thanks for running the tests. Good idea, I added it to #2628: when dapi raises the TTL above the configured value, it logs both. It does this once, and again only if the effective value changes, because eviction runs every 30 s and many hosts still pass 1200.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2627](https://github.com/gonka-ai/gonka/issues/2627) every hour.
