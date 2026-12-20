---
title: "#344 — Intersection between update of `epoch_length` params and PoC procedure can lead to consensus failure"
source: https://github.com/gonka-ai/gonka/issues/344
issue_number: 344
synced_at: 2026-12-20T01:06:55Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Intersection between update of `epoch_length` params and PoC procedure can lead to consensus failure
    <span class="issues-number">#344</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/tcharchian">@tcharchian</a> opened 2025-09-05 17:52 UTC</span>
    <span class="issues-meta-item">3 comments</span>
    <span class="issues-meta-item">Updated 2026-12-18 13:25 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
- [consensus-failure-epoch-length.log](https://github.com/user-attachments/files/22176980/consensus-failure-epoch-length.log)
- https://github.com/gonka-ai/gonka/blob/f0a36298bddf8ba7f924b30ac289ad7f50a7a8d8/inference-chain/x/inference/keeper/power.go#L53
```
node      | 1:53AM INF NewPocStart blockHeight=446 module=x/inference subsystem=Stages
node      | 1:53AM ERR CreateEpochGroup: Root epoch group data already exists epochIndex=3 module=x/inference subsystem=EpochGroup
node      | 1:53AM ERR Unable to create epoch group error="epoch group data already exists for the given poc start block height and model id" module=x/inference subsystem=EpochGroup
node      | 1:53AM ERR error in proxyAppConn.FinalizeBlock err="epoch group data already exists for the given poc start block height and model id" module=state
node      | 1:53AM ERR CONSENSUS FAILURE!!! err="failed to apply block; error epoch group data already exists for the given poc start block height and model id" module=consensus stack="goroutine 49 [running]:\nruntime/debug.Stack()\n\t/usr/local/go/src/runtime/debug/stack.go:26 +0x5e\ngithub.com/cometbft/cometbft/consensus.(*State).receiveRoutine.func2()\n\t/go/pkg/mod/github.com/cometbft/cometbft@v0.38.17/consensus/state.go:801 +0x46\npanic({0x4a030e0?, 0xc00213e990?})\n\t/usr/local/go/src/runtime/panic.go:785 +0x132\ngithub.com/cometbft/cometbft/consensus.(*State).finalizeCommit(0xc002e39508, 0x1be)\n\t/go/pkg/mod/github.com/cometbft/cometbft@v0.38.17/consensus/state.go:1781 +0xde5\ngithub.com/cometbft/cometbft/consensus.(*State).tryFinalizeCommit(0xc002e39508, 0x1be)\n\t/go/pkg/mod/github.com/cometbft/cometbft@v0.38.17/consensus/state.go:1682 +0x2e8\ngithub.com/cometbft/cometbft/consensus.(*State).enterCommit.func1()\n\t/go/pkg/mod/github.com/cometbft/cometbft@v0.38.17/consensus/state.go:1617 +0x9c\ngithub.com/cometbft/cometbft/consensus.(*State).enterCommit(0xc002e39508, 0x1be, 0x0)\n\t/go/pkg/mod/github.com/cometbft/cometbft@v0.38.17/consensus/state.go:1655 +0xc2f\ngithub.com/cometbft/cometbft/consensus.(*State).addVote(0xc002e39508, 0xc002d001a0, {0xc0040a4060, 0x28})\n\t/go/pkg/mod/github.com/cometbft/cometbft@v0.38.17/consensus/state.go:2343 +0x1e8d\ngithub.com/cometbft/cometbft/consensus.(*State).tryAddVote(0xc002e39508, 0xc002d001a0, {0xc0040a4060?, 0x0?})\n\t/go/pkg/mod/github.com/cometbft/cometbft@v0.38.17/consensus/state.go:2067 +0x26\ngithub.com/cometbft/cometbft/consensus.(*State).handleMsg(0xc002e39508, {{0x620d620, 0xc003e34590}, {0xc0040a4060, 0x28}})\n\t/go/pkg/mod/github.com/cometbft/cometbft@v0.38.17/consensus/state.go:929 +0x38b\ngithub.com/cometbft/cometbft/consensus.(*State).receiveRoutine(0xc002e39508, 0x0)\n\t/go/pkg/mod/github.com/cometbft/cometbft@v0.38.17/consensus/state.go:836 +0x3f1\ncreated by github.com/cometbft/cometbft/consensus.(*State).OnStart in goroutine 1\n\t/go/pkg/mod/github.com/cometbft/cometbft@v0.38.17/consensus/state.go:398 +0x10c\n"
node      | 1:53AM INF service stop impl=baseWAL module=consensus msg="Stopping baseWAL service" wal=/root/.inference/data/cs.wal/wal
```
</div>

---

## 💬 Comments (3)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tcharchian">@tcharchian</a></span>
    <span class="issues-meta-item">commented 2026-01-28 22:26 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@DimaOrekhovPS or @patimen please give more details for this task</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tcharchian">@tcharchian</a></span>
    <span class="issues-meta-item">commented 2026-02-28 00:31 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@patimen please give more details for this task</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/yaUrich">@yaUrich</a></span>
    <span class="issues-meta-item">commented 2026-12-18 13:25 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Community DevNet halted on this path on 2026-10-17 at 19:56 UTC. Chain <code>v0.2.16-post1</code> (<code>136041c</code>).</p>
<p>Observed:
- Epoch 9595 was effective: PoC start <code>813230</code>, <code>epoch_length</code> 360. Epoch 9596 started PoC at <code>813590</code>, and its validator switch was due at <code>813715</code>.
- <code>epoch_length</code> changed 360 → 1080 at <code>813698</code> and 1080 → 1500 at <code>813845</code>.
- The switch at <code>813715</code> never ran. Epoch 9596 kept <code>effective_block_height</code> 0, and 9595 stayed effective.
- At <code>814730</code> (<code>813230 + 1500</code>) the PoC start fired again. Log: <code>CreateEpochGroup: Root epoch group data already exists epochIndex=9596</code>. <code>FinalizeBlock</code> returned <code>epoch group data already exists for the given poc start block height and model id</code>.
- The application stopped at <code>814729</code>. Nine validators report the same app hash at that height.</p>
<p>Code reading, not a test run:
- <code>EndBlock</code> builds the epoch context from the effective epoch and the current params (<a href="https://github.com/gonka-ai/gonka/blob/f808d831f2d44520f74a4952d7790f5ae259850a/inference-chain/x/inference/module/module.go#L426-L432">module.go#L426-L432</a>).
- With length 1080, <code>813715</code> falls inside epoch 9595 again (next PoC start <code>813230 + 1080</code>). The switch of 9596 is never matched (<a href="https://github.com/gonka-ai/gonka/blob/f808d831f2d44520f74a4952d7790f5ae259850a/inference-chain/x/inference/types/epoch_context.go#L26-L52">epoch_context.go#L26-L52</a>, <a href="https://github.com/gonka-ai/gonka/blob/f808d831f2d44520f74a4952d7790f5ae259850a/inference-chain/x/inference/types/epoch_context.go#L169-L174">#L169-L174</a>, <a href="https://github.com/gonka-ai/gonka/blob/f808d831f2d44520f74a4952d7790f5ae259850a/inference-chain/x/inference/types/epoch_context.go#L187-L192">#L187-L192</a>).
- The next PoC start creates epoch 9596 from 9595 a second time (<a href="https://github.com/gonka-ai/gonka/blob/f808d831f2d44520f74a4952d7790f5ae259850a/inference-chain/x/inference/module/module.go#L517-L544">module.go#L517-L544</a>, <a href="https://github.com/gonka-ai/gonka/blob/f808d831f2d44520f74a4952d7790f5ae259850a/inference-chain/x/inference/keeper/power.go#L50-L54">power.go#L50-L54</a>).
- <code>UpdateParams</code> applies the change at once, with no timing check (<a href="https://github.com/gonka-ai/gonka/blob/f808d831f2d44520f74a4952d7790f5ae259850a/inference-chain/x/inference/keeper/msg_server_update_params.go#L12-L33">msg_server_update_params.go#L12-L33</a>).
- This code is the same in tag <code>release/v0.2.17</code> (<code>f808d83</code>) and <code>main</code> (<code>92cde29</code>). No reproduction was run on <code>v0.2.17</code>.</p>
<p>Suggestions:
- #2283 would reject the first change: <code>813698</code> is past the old next PoC start <code>813590</code>. These heights fit as a regression case in its <code>epoch_timing_change_test.go</code>.
- The guard from #2283 is not in <code>release/v0.2.17</code>, <code>upgrade-v0.2.18</code> or <code>main</code> yet.</p>
<p>Details: paranjko/external-test-lab#267</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #344](https://github.com/gonka-ai/gonka/issues/344) every hour.
