---
title: "#2533 — test(runtimeconfig): TestAdaptive_BootUnimplemented_StartsChain is flaky"
source: https://github.com/gonka-ai/gonka/issues/2533
issue_number: 2533
synced_at: 2026-12-25T14:53:34Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    test(runtimeconfig): TestAdaptive_BootUnimplemented_StartsChain is flaky
    <span class="issues-number">#2533</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/Dzyamon">@Dzyamon</a> opened 2026-12-21 10:02 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-21 10:02 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
`TestAdaptive_BootUnimplemented_StartsChain` (`common/runtimeconfig/client/adaptive_provider_test.go`) waits until `ActiveSource()` reports `chain` and then reads `p.Snapshot().ParamsBlockHeight` once. `startChain` stores the new active source before it runs the initial chain fetch (`runner.refresh(initCtx)`), so the read can land between the two and see an empty snapshot:

```
--- FAIL: TestAdaptive_BootUnimplemented_StartsChain (0.10s)
    adaptive_provider_test.go:299:
        Error:    Not equal:
                  expected: 100
                  actual  : 0
```

It fails about once in 30 runs on an idle machine, more often under load. If the fake chain fetch takes 10 ms (inside the test's own 50 ms `InitialTimeout`), it fails every time. CI runs this package in `devshard-testenv.yml` (`make ci-testenv-runtimeconfig`), so the flake can fail unrelated PRs.

The other chain-switch tests already wait with `waitChainHeight` after `waitActiveSource`, for example `TestAdaptive_OnEpochChange_FiresOnceOnChainTransition`. I'll send a PR that does the same here.

</div>

---

> 🔄 **Auto-synced** from [Issue #2533](https://github.com/gonka-ai/gonka/issues/2533) every hour.
