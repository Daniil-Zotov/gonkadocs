---
title: "#2550 — [BUG] The v0.2.18 upgrade test package does not compile on upgrade-v0.2.18"
source: https://github.com/gonka-ai/gonka/issues/2550
issue_number: 2550
synced_at: 2026-12-23T17:58:03Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-closed"><svg viewBox="0 0 16 16"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"/></svg></span>
    [BUG] The v0.2.18 upgrade test package does not compile on upgrade-v0.2.18
    <span class="issues-number">#2550</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Closed</span>
    <span class="issues-meta-item"><a href="https://github.com/kaileido">@kaileido</a> opened 2026-12-22 17:28 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-23 10:28 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary
On `upgrade-v0.2.18` at 04e10e9f7 the tests in `inference-chain/app/upgrades/v0_2_18` do not build, so none of the upgrade handler tests run.

## Impact
- Affected: everyone who runs the chain tests on this branch, CI included. No node is affected, the production code builds.
- Likelihood: always.

## Detailed description
#2544 added `legacy_module_versions_test.go` with a call to `CreateUpgradeHandler`. #2524 added two store arguments to that function. Each was correct alone; after both merges the call in the test has two arguments too few.

To reproduce:

```sh
cd inference-chain
go vet ./app/upgrades/v0_2_18/
```

```
app/upgrades/v0_2_18/legacy_module_versions_test.go:86:114: not enough arguments in call to CreateUpgradeHandler
```

</div>

---

> 🔄 **Auto-synced** from [Issue #2550](https://github.com/gonka-ai/gonka/issues/2550) every hour.
