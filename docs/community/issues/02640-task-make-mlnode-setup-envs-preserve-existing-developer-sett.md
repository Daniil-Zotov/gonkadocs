---
title: "#2640 — [TASK] Make mlnode setup-envs preserve existing developer settings on reruns"
source: https://github.com/gonka-ai/gonka/issues/2640
issue_number: 2640
synced_at: 2026-12-30T17:46:36Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [TASK] Make mlnode setup-envs preserve existing developer settings on reruns
    <span class="issues-number">#2640</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/yingxiong55889-hub">@yingxiong55889-hub</a> opened 2026-12-30 12:23 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-30 12:23 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
### What and why

Someone adding a missing package environment file can lose the other settings by repeating the documented `make setup-envs` step. The [root recipe](https://github.com/gonka-ai/gonka/blob/44ec61a3f4f0585c4404f02be5c9c92bd2b53184/mlnode/Makefile#L23-L37) calls the api, pow and train recipes, which each truncate their local `.env`. It then rewrites the root template. The separate benchmarks recipe also truncates its file when invoked directly.

I extracted the file-writing statements into disposable directories with `DEMO_PATH=keep-me`. All five lost the marker. A create-if-missing guard preserved it and still initialized absent files. This checked the shell statements in isolation, without running the full Make targets.

### Done criteria

- [ ] A fresh setup creates the same templates as today.
- [ ] A second run preserves existing files byte for byte. Removing one package file and rerunning restores just that file.
- [ ] Direct package setup behaves consistently, including benchmarks. A fixture test covers fresh, repeated and partial setup. The README explains how to intentionally regenerate a template.

### Context

Could I take this on if maintainers agree with the scope? My estimate is two days from assignment. I used AI for the reproduction and would disclose AI assistance in the PR.

Under the [contributor reward program](https://gonka.ai/docs/bounty-program/), would you consider **50 USDT total** for the five recipes, regression test and documentation? I understand rewards require a governance vote. Could you clarify eligibility, acceptance requirements and the possible payout network and timing before assignment?

</div>

---

> 🔄 **Auto-synced** from [Issue #2640](https://github.com/gonka-ai/gonka/issues/2640) every hour.
