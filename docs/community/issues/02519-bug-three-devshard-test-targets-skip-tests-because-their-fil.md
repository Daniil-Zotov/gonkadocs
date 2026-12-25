---
title: "#2519 — [BUG] Three devshard test targets skip tests because their filters use old names"
source: https://github.com/gonka-ai/gonka/issues/2519
issue_number: 2519
synced_at: 2026-12-25T20:39:28Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] Three devshard test targets skip tests because their filters use old names
    <span class="issues-number">#2519</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-20 01:24 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-20 01:24 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

I found three targets in `devshard/testenv/Makefile` that still select tests by their old names. Two select only part of the intended suite. The gateway smoke target selects no tests at all.

## Motivation

The README lists five failure scenarios for `citest-adversarial`. A passing result can leave developers thinking the gateway handled a missing first response chunk or an HTTP 503 even though the target skipped both checks.

## Impact

The testenv CI matrix includes `citest-adversarial`. The other two gaps affect developers who invoke those targets directly.

## Detailed description

Compare each target's `-run` filter with the test functions in `devshard/testenv/citest/`:

- `citest-adversarial` looks for numbered prefixes. Only `TestA4_BadWarmKey` and `TestA5_ErrorFinishMiss` match. It misses `TestLostFirstChunk`, `TestMLUpstream5xx` and `TestStaleEscrow`.
- `citest-height-sync-dapi-compat` selects two tests but misses the check that the mock API serves advancing block heights. The filter names `TestHeightSync_MockDapiBlockLatest`, while the test is `TestHeightSync_MockDapiBlockAt`.
- `test-gateway-smoke` looks for `TestGatewayPhase7_Smoke`. The single-host gateway test is named `TestGatewaySingleHostSmoke`.

Fix: #2010

</div>

---

> 🔄 **Auto-synced** from [Issue #2519](https://github.com/gonka-ai/gonka/issues/2519) every hour.
