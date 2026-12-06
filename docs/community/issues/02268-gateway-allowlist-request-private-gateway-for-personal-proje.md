---
title: "#2268 — Gateway allowlist request — private gateway for personal projects"
source: https://github.com/gonka-ai/gonka/issues/2268
issue_number: 2268
synced_at: 2026-12-06T00:14:29Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Gateway allowlist request — private gateway for personal projects
    <span class="issues-number">#2268</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vadsonvads">@vadsonvads</a> opened 2026-11-14 17:28 UTC</span>
    <span class="issues-meta-item">1 comment</span>
    <span class="issues-meta-item">Updated 2026-11-30 22:48 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
**Operator:** @vadsonvads
**Public contact:** https://github.com/vadsonvads
**Escrow creator address:** `gonka1q7mgr3lzkfcmaxvwwp70vt0p5mnr47zkmtll7r`
**Initial model:** `MiniMaxAI/MiniMax-M2.7`

Please consider adding this dedicated address to `devshard_escrow_params.allowed_creator_addresses` on `gonka-mainnet`.

I plan to operate a private, self-hosted gateway for my own applications. I want to keep custody of the escrow signing key and settle inference charges directly on-chain in GNK. I'll start by testing a single escrow and a chat-completion request, then connect my applications.

I'll fund the creator account after verifying that it has been added on-chain. Thank you for considering the request.
</div>

---

## 💬 Comments (1)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tcharchian">@tcharchian</a></span>
    <span class="issues-meta-item">commented 2026-11-30 22:48 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Hi @vadsonvads! As you noted, allowlisting is an on-chain governance decision, so this registers intent but timing/inclusion aren't guaranteed.</p>
<p>Before waiting on that, one question since it changes the fastest path: for private, personal-project use, do you actually need to self-host? <a href="https://github.com/gonka-ai/gonka/issues/1363">OpenBroker</a> (https://openbroker.gonka.gg/) is OpenAI-compatible, no markup (1-to-1 with escrow cost), no governance wait — you'd have a private endpoint for your applications within minutes, and it fits on-demand personal use well since you only spend against actual usage.</p>
<p>If you try it and something genuinely doesn't fit your setup, say so here. If you need anything along the way, the OpenBroker folks are around — cc @gonkalabs</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2268](https://github.com/gonka-ai/gonka/issues/2268) every hour.
