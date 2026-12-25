---
title: "#2508 — [BUG] Testermint starts multiple devshardctl proxies on the first escrow"
source: https://github.com/gonka-ai/gonka/issues/2508
issue_number: 2508
synced_at: 2026-12-25T06:26:43Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] Testermint starts multiple devshardctl proxies on the first escrow
    <span class="issues-number">#2508</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/EazyHood">@EazyHood</a> opened 2026-12-18 21:05 UTC</span>
    <span class="issues-meta-item">1 comment</span>
    <span class="issues-meta-item">Updated 2026-12-19 18:38 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

In [the parallel test](https://github.com/EazyHood/gonka/actions/runs/50370289790/job/155413959570), all six ports returned escrow 1 even though Testermint started them with IDs 1 through 6. The first round of chats failed with HTTP 502 on a conflicting write for escrow 1, nonce 1.

## Motivation

This can also stop [the PostgreSQL pruning test](https://github.com/EazyHood/gonka/actions/runs/50370289790/job/155413959558) before it checks retention. After the first settlement, the next gateway returned HTTP 200 with `phase=not_found` and zero runtimes. The next chat returned 502.

## Impact

- Developers running multi-escrow Testermint tests on the same API container are affected. I reproduced the problem on the v0.2.18 upgrade base `bef5b5d0` with PostgreSQL 18.1.
- It occurs when the proxies share a PostgreSQL gateway registry. The evidence here concerns the test fixture.

## Detailed description

1. Run the parallel session test in `DevshardVersiondAdvancedTests` with Testermint’s default database settings.
2. Before sending chats, compare each proxy’s `/v1/status` response with its requested escrow ID. Ports 18081–18086 reported `1, 1, 1, 1, 1, 1`.
3. [LocalInferencePair](https://github.com/gonka-ai/gonka/blob/bef5b5d06dc862281a817303f7d358d29d528c3d/testermint/src/main/kotlin/LocalInferencePair.kt#L1179-L1183) sets separate directories. The [API container](https://github.com/gonka-ai/gonka/blob/bef5b5d06dc862281a817303f7d358d29d528c3d/local-test-net/docker-compose-base.yml#L63-L67) supplies `PGHOST`, so [the gateway store](https://github.com/gonka-ai/gonka/blob/bef5b5d06dc862281a817303f7d358d29d528c3d/devshard/cmd/devshardctl/gateway_store_factory.go#L25-L55) uses PostgreSQL. Once the first proxy has initialized the registry, [startup skips the environment bootstrap](https://github.com/gonka-ai/gonka/blob/bef5b5d06dc862281a817303f7d358d29d528c3d/devshard/cmd/devshardctl/main.go#L174-L182).

I reproduced the six identical IDs with the gateway code in one Go test process and the project’s mock chain. After I marked escrow 1 settled and reopened the second store, the empty gateway returned 502. With `DEVSHARD_STORAGE_MODE=sqlite` scoped to the test gateways, the IDs became `1, 2, 3, 4, 5, 6`. Reopening the second store still gave escrow 2. In a separate host storage test, sessions, diffs and signatures stayed in PostgreSQL and only the selected epoch was pruned. I haven’t run the full suite with the change.

I can take this on if the team agrees. I’d also check the active escrow ID before declaring each proxy ready.
</div>

---

## 💬 Comments (1)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/qdanik">@qdanik</a></span>
    <span class="issues-meta-item">commented 2026-12-19 18:38 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>devshardctl has been removed in devshard/v7</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2508](https://github.com/gonka-ai/gonka/issues/2508) every hour.
