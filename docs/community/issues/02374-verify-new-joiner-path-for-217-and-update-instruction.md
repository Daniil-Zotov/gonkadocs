---
title: "#2374 — Verify New Joiner Path for 2.17 and update instruction"
source: https://github.com/gonka-ai/gonka/issues/2374
issue_number: 2374
synced_at: 2026-12-04T18:07:56Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Verify New Joiner Path for 2.17 and update instruction
    <span class="issues-number">#2374</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/maria-mitina">@maria-mitina</a> opened 2026-12-04 11:25 UTC</span>
    <span class="issues-meta-item">1 comment</span>
    <span class="issues-meta-item">Updated 2026-12-04 12:08 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #4cbc0f; color: #24292f; border-color: #4cbc0f;">up-for-grabs</span></div>
</div>

<div class="issues-content" markdown="1">
Given access to the host in testnet environment, use [our instruction as guidance](https://github.com/gonka-ai/gonka/blob/testnet/main/test-net-cloud/nebius/docs/testnet-2.17-join-instruction-4.md), and bring the given host to the fleet of Testnet4. Testnet4 dashboard will reflect your new host when it has sync'ed here [http://xj7-5.s.filfox.io:19242/dashboard/gonka/validator](http://xj7-5.s.filfox.io:19242/dashboard/gonka/validator)

For fund transfer to the new account reach out to @maria-mitina.

Task:
1. bring the host in the fleet 
2. Sync, confirm block syncing and signing, confirm the participation in POC, cPOC, confirm correct weight distribution after introduction to the fleet. Create a concise report on the outcome and findings. 
3. If there are gaps with the instruciton, update the instruction via a PR to testnet/main and tag @maria-mitina as reviewer. 
4. If there are gaps in [Quickstart](https://gonka.ai/docs/host/quickstart/), report to @maria-mitina and @tcharchian






</div>

---

## 💬 Comments (1)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ismail-akh">@ismail-akh</a></span>
    <span class="issues-meta-item">commented 2026-12-04 12:08 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Happy to take this up</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2374](https://github.com/gonka-ai/gonka/issues/2374) every hour.
