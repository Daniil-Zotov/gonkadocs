---
title: "#2586 — [TASK] Seeded ECIES must not depend on `godebug cryptocustomrand=1`"
source: https://github.com/gonka-ai/gonka/issues/2586
issue_number: 2586
synced_at: 2026-12-25T20:39:07Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [TASK] Seeded ECIES must not depend on `godebug cryptocustomrand=1`
    <span class="issues-number">#2586</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-24 12:15 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-24 12:15 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
### What and why

The DKG complaint check re-encrypts a dealer's share with the disclosed seed and compares the result with the stored ciphertext byte for byte. Since Go 1.26, `ecdsa.GenerateKey` ignores the supplied reader, so the ephemeral key no longer comes from the seed and every honest dealer response fails (#1860). #2441 and #2498 keep the old behaviour with `godebug cryptocustomrand=1` in the chain and DAPI `go.mod`, with a TODO to remove it once gonka-ai/cosmos-sdk#29 lands. #2441 notes that Go plans to remove this setting.

gonka-ai/cosmos-sdk#29 makes ECIES read the secp256k1 ephemeral key from the reader itself, the way Go 1.25 did, so the ciphertexts stay byte for byte the same without the setting.

### Done criteria

- [ ] gonka-ai/cosmos-sdk#29 is merged, and the chain and DAPI use an SDK release with it.
- [ ] `godebug cryptocustomrand=1` and its TODO are gone from `inference-chain/go.mod` and `decentralized-api/go.mod`.
- [ ] The DKG complaint tests from #1860 and the `x/bls/keeper` complaint tests pass without the setting.

### Context

#1860, #2441, #2498, #1821, #1719

Fix: gonka-ai/cosmos-sdk#29

</div>

---

> 🔄 **Auto-synced** from [Issue #2586](https://github.com/gonka-ai/gonka/issues/2586) every hour.
