---
title: "#2180 — devshard: MLNode capacity is released before streaming response consumption"
source: https://github.com/gonka-ai/gonka/issues/2180
issue_number: 2180
synced_at: 2026-12-25T14:53:24Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    devshard: MLNode capacity is released before streaming response consumption
    <span class="issues-number">#2180</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/ilyar">@ilyar</a> opened 2026-10-30 07:01 UTC</span>
    <span class="issues-meta-item">9 comments</span>
    <span class="issues-meta-item">Updated 2026-12-24 04:43 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span></div>
</div>

<div class="issues-content" markdown="1">
The standalone inference engine releases the NodeManager slot before the caller consumes the MLNode response body, so a streaming response can still be generating after its slot becomes available again

## Source evidence

The affected deployment uses `ghcr.io/gonka-ai/versiond:0.2.16-devshard-v6-rc1`, an image listed in the official [devshard/v6.0.0-rc1 release](https://github.com/gonka-ai/gonka/releases/tag/devshard/v6.0.0-rc1), with the DevShard runtime reporting `v6.0.0-rc1`

The lifecycle finding below comes from inspection of [engine.go at the release commit](https://github.com/gonka-ai/gonka/blob/6a41bc3429d1029dc787a3bc04f1a14f201be006/devshard/cmd/devshardd/inference/engine.go), rather than an isolated reproduction inside the image

`versiond` is the container image, while `devshardd` is the versioned binary it launches

- `executeMLRequest` passes `httpClient.Do` as the callback to `doWithLockedNode`
- `doWithLockedNode` calls `releaseNode` after that callback returns, then returns the response to its caller
- Streaming response processing happens afterwards in [execute.go](https://github.com/gonka-ai/gonka/blob/6a41bc3429d1029dc787a3bc04f1a14f201be006/devshard/cmd/devshardd/inference/execute.go)
- The passive fallback path also releases its local capacity reservation before returning the response

For a streaming response, receiving HTTP headers is not the end of generation, so this lifecycle does not bound active streaming work by `max_concurrent`

## Expected behaviour

Keep the execution reservation until the response body reaches its terminal state or is closed, release exactly once on success, cancellation and failure, and define how upstream work that continues after client cancellation is accounted for

## Reproduction to add

Use an ML endpoint that flushes response headers and one SSE chunk, then waits before completing the body, configure one available NodeManager slot and start a second inference while the first body is still open

Check the ordering of acquire, response headers, release and body completion, the second request must not acquire the same capacity before the first execution releases it

Repeat for the passive fallback path and for response-body read failures

## Verification boundary

This report is based on source inspection, the isolated reproduction above has not been executed and the contribution to any particular deployment's overload has not been quantified

The finding is separate from [gateway quarantine recovery](https://github.com/gonka-ai/gonka/issues/1506) and [speed-up hedging amplification](https://github.com/gonka-ai/gonka/issues/2105)


</div>

---

## 💬 Comments (9)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Ryanchen911">@Ryanchen911</a></span>
    <span class="issues-meta-item">commented 2026-11-04 06:16 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>This still reproduces on devshard/v7 (860cd69d5): the test from #2183 fails there with releases=1, and engine.go is the same as on v6.
Planned fix:
-doWithLockedNode keeps the slot after a 2xx/4xx response and wraps resp.Body. The wrapper releases the slot once, when the body -is closed. Both callers already close it after reading the stream.
-Transport errors and 5xx still release right away.
-A read error before EOF releases with TRANSPORT_ERROR instead of SUCCESS.
-The release runs even if the request context was cancelled.
-The fallback path (doWithFallbackNodes) frees its local capacity slot the same way.
-The test from #2183 is the regression test, with extra cases for a stream that breaks mid-way, a cancelled request and the fallback path.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/startupcompliancekit">@startupcompliancekit</a></span>
    <span class="issues-meta-item">commented 2026-11-06 18:12 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Is any unclaimed, separately rewarded work still available on #2180 now that #2213 includes the lifecycle fix and the follow-up from Ryanchen911/gonka#5?</p>
<p>If maintainers need independent integration/regression validation, I can take a bounded task covering delayed streams, capacity-one concurrent admission, completion/read-error/cancellation cleanup, and known/unknown passive fallback against the current fix. This is an offer to cover an agreed remaining task, not a claim that those tests are missing from #2213.</p>
<p>Before I start, please confirm the remaining deliverable and acceptance criteria, target branch, and stablecoin reward amount with its review and Host-approval conditions. If the existing PR covers all available work and no additional paid scope remains, please confirm that so duplicate work can be avoided.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/yaUrich">@yaUrich</a></span>
    <span class="issues-meta-item">commented 2026-12-18 13:25 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Data from Community DevNet on what the early release does to the node choice inside one participant.</p>
<p>Setup: participant API <code>0.2.15-post3</code>, DevShard <code>v6.0.0</code>, node2 with two ML nodes (its own and node13), <code>Qwen/Qwen3-4B-Thinking-2507</code>, ML node <code>4.0.0-sigma3</code>. The release point is unchanged in tag <code>devshard/v6.1.0</code> (<a href="https://github.com/gonka-ai/gonka/blob/f12526a671d838ea4c349accdaf7192caba78637/devshard/cmd/devshardd/inference/engine.go#L232-L257"><code>engine.go</code> L232–L257</a>), and so is the node choice in <code>release/v0.2.17</code> (<a href="https://github.com/gonka-ai/gonka/blob/f808d831f2d44520f74a4952d7790f5ae259850a/decentralized-api/broker/broker.go#L630-L640"><code>broker.go</code> L630–L640</a>).</p>
<ul>
<li>The lock was held for 0.1 to 0.2 s per request while answers took 15 to 50 s. The API log shows <code>lockCount=0</code> at almost every choice, so both nodes tie.</li>
<li>At a tie, <code>getLeastBusyNode</code> takes the first node of the <code>b.nodes</code> map walk. In a map of up to 8 entries, Go 1.24 and later start the walk at a random one of 8 slots, and keys sit in insertion order. So the node added first wins 7 of 8 ties, not half. A simulation with two keys gave 87.5 %.</li>
<li>On 2026-12-03, node2's own ML node got 1422 requests and node13 got 430 (77 %), with no errors. In a ramp on 2026-12-04, node13 got 8 % of the generated tokens at 1 rps and 13 % at 2 rps. From 3 rps, when vLLM on the first node queued and headers came later, it got 45 % and 55 %.</li>
<li>Not explained: at another participant (node8, <code>Qwen/Qwen3-8B</code>) the split was close to even, 2124 requests to its own ML node and 2382 to node5.</li>
</ul>
<p>With #2213 the lock count would carry the load. A random pick among tied nodes in <code>getLeastBusyNode</code> would also remove the insertion-order bias.</p>
<p>Details: paranjko/external-test-lab#420.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Ryanchen911">@Ryanchen911</a></span>
    <span class="issues-meta-item">commented 2026-12-21 00:14 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Thanks @yaUrich for the DevNet measurements. The 0.1–0.2 s lock time versus 15–50 s of generation makes the impact clear.</p>
<h1>2213 keeps the MLNode slot until the response stream ends, errors, is cancelled, or is closed. This covers both the dAPI lock and the local fallback slot. It leaves tie-breaking between equally loaded nodes unchanged.</h1>
<p>Could a maintainer merge #2213 so @yaUrich can rerun the same workload on node2 and compare the results with the 77/23 request split?</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/yaUrich">@yaUrich</a></span>
    <span class="issues-meta-item">commented 2026-12-23 11:25 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Yes, I can rerun it on DevNet. Once a DevShard build includes #2213, I'll repeat the same load through node2 and post the split next to 77/23.</p>
<h1>2213 targets <code>devshard-0.2.x-v6</code>. Is it also planned for <code>devshard/v7</code>?</h1>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Code7unner">@Code7unner</a></span>
    <span class="issues-meta-item">commented 2026-12-23 13:39 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I ran the <code>engine_test.go</code> tests from #2213 against unmodified <code>devshard/v7</code> at <code>dd8c2f3c</code>. Three of the four fail, so v7 still releases the slot when the response headers arrive:</p>
<ul>
<li><code>TestDoWithLockedNodeKeepsSlotUntilStreamingBodyCompletes</code></li>
<li><code>TestDoWithLockedNodeReleasesABrokenStreamAsTransportErrorOnce</code></li>
<li><code>TestFallback_HoldsLocalSlotUntilBodyClosed</code></li>
</ul>
<p>The #2213 diff applies to <code>devshard/v7</code> without conflicts.</p>
<p>@Ryanchen911 are you planning a v7 version? If not, I can open one with the original commits and authorship kept, and run the full module tests on it.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Ryanchen911">@Ryanchen911</a></span>
    <span class="issues-meta-item">commented 2026-12-24 03:53 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@Code7unner Thanks for verifying this on v7! I'm planning to port #2213 to v7 myself to keep both versions in sync. I'd appreciate your independent testing and feedback once the PR is up.</p>
<p>@yaUrich Yes, the fix is planned for v7 as well.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Code7unner">@Code7unner</a></span>
    <span class="issues-meta-item">commented 2026-12-24 04:14 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@Ryanchen911 Sounds good, I'll test your PR once it's up.</p>
<p>I already tried the port locally, so here is what I found:</p>
<ul>
<li>The four commits from #2213 cherry-pick cleanly onto <code>devshard/v7</code> at <code>c528e216</code>, and <code>go test -race ./cmd/devshardd/inference/</code> passes there.</li>
<li>golangci-lint 2.6.2 reports one new errcheck issue: the ignored <code>b.closeBody()</code> in <code>slotBody.finish</code> (<code>slot_body.go</code>). <code>_ = b.closeBody()</code> fixes it.</li>
<li>
<h1>2516 changes the same functions and conflicts with this fix in <code>engine.go</code>. It also adds an argument to <code>doWithLockedNode</code>, so whichever merges second has to update the tests.</h1>
</li>
</ul>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Ryanchen911">@Ryanchen911</a></span>
    <span class="issues-meta-item">commented 2026-12-24 04:32 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I’ve ported the fix from #2213 to <code>devshard/v7</code> and opened <a href="https://github.com/gonka-ai/gonka/pull/2575">#2575</a> for review. Thank you.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2180](https://github.com/gonka-ai/gonka/issues/2180) every hour.
