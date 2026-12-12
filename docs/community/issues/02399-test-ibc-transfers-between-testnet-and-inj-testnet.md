---
title: "#2399 — Test IBC transfers between testnet and INJ testnet"
source: https://github.com/gonka-ai/gonka/issues/2399
issue_number: 2399
synced_at: 2026-12-12T11:14:12Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-closed"><svg viewBox="0 0 16 16"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"/></svg></span>
    Test IBC transfers between testnet and INJ testnet
    <span class="issues-number">#2399</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Closed</span>
    <span class="issues-meta-item"><a href="https://github.com/maria-mitina">@maria-mitina</a> opened 2026-12-07 11:42 UTC</span>
    <span class="issues-meta-item">4 comments</span>
    <span class="issues-meta-item">Updated 2026-12-12 01:52 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #4cbc0f; color: #24292f; border-color: #4cbc0f;">up-for-grabs</span></div>
</div>

<div class="issues-content" markdown="1">
using testnet3 with 2.17 latest installed verify IBC transfers 
report on transactions, anomalies, errors in the logs
with references to tx on testnet3
</div>

---

## 💬 Comments (4)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ismail-akh">@ismail-akh</a></span>
    <span class="issues-meta-item">commented 2026-12-07 11:48 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I'll take this one, please assign it to me.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tesselworksHQ">@tesselworksHQ</a></span>
    <span class="issues-meta-item">commented 2026-12-07 11:49 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I'm from Tessel Works and I'd like to take this one (I have open devshard PRs here: #2392, #2386).</p>
<p>I don't run a testnet3 node myself, so I'd need the same kind of access #2374 got: a testnet3 host (SSH) with 2.17 latest and the Hermes relayer from <code>test-net-cloud/nebius/bridge/</code>, or a reachable testnet3 chain-rpc/API endpoint plus some testnet GNK on an address I give you. If the Injective-side relayer key needs faucet INJ/USDT, I can ask the Injective testnet faucet for it.</p>
<p>What I'd run and report, each with testnet3 / injective-888 tx hashes:
1. Gonka -&gt; Injective: ngonka over the existing channel; balance and <code>ibc/...</code> denom on the Injective side.
2. Injective -&gt; Gonka: INJ and testnet USDT (<code>peggy0x...</code>) back; check the <code>ibc/HASH</code> on Gonka against <code>denom-trace</code>.
3. Round trip: send the voucher back to its source and check it unescrows (escrow balance before/after).
4. Failure paths: a packet timeout (short <code>--timeout-height</code>) -&gt; refund; a bad receiver address -&gt; ack error -&gt; refund; an amount above balance.
5. Relayer side: pending packets, <code>hermes clear packets</code>, and anything odd in the node/hermes logs (excerpts with timestamps).</p>
<p>Ready to start as soon as there's access.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/maria-mitina">@maria-mitina</a></span>
    <span class="issues-meta-item">commented 2026-12-08 16:13 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian the task was completed well. </p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ismail-akh">@ismail-akh</a></span>
    <span class="issues-meta-item">commented 2026-12-12 01:52 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Gonka wallet for the contributor reward: <code>gonka1r7le8nxnfppauu7ysxcnry8ycg69hvkdhp442p</code></p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2399](https://github.com/gonka-ai/gonka/issues/2399) every hour.
