---
title: "#124 – Upgrade Proposal: v0.2.17"
description: "Upgrade Proposal: v0.2.17

The v0.2.17 upgrade introduces decode-based Proof of Compute (PoC), which measures how fast hosts generate tokens. The first Confirmation PoC of each epoch runs a trial with"
template: proposals-proposals-main.html
---

# #124 – Upgrade Proposal: v0.2.17

<div class="prop-detail-header" markdown="1">

<div class="prop-badge-row"><span class="prop-badge prop-voting">Voting</span><span class="prop-vote-countdown prop-vote-countdown-detail" data-deadline="2026-12-17T09:28:01.055565973Z"></span></div>

**Proposal ID:** `124`

**Type:** Software Upgrade

**Submit:** 2026-12-15 09:25 UTC

**Voting:** 2026-12-15 09:28 UTC → 2026-12-17 09:28 UTC

**Proposer:** [`gonka18vmr86x9pjmldpckswsfc6lpvapm6u7zm47cn2`](https://gonka.gg/address/gonka18vmr86x9pjmldpckswsfc6lpvapm6u7zm47cn2){:target="_blank"}

**Metadata:** [https://github.com/gonka-ai/gonka/blob/aa9093efd129af54ac4b0e5af9119c31ce46e833/proposals/governance-artifacts/update-v0.2.17/README.md](https://github.com/gonka-ai/gonka/blob/aa9093efd129af54ac4b0e5af9119c31ce46e833/proposals/governance-artifacts/update-v0.2.17/README.md)



[View on gonka.gg](https://gonka.gg/network/proposals/124){:target="_blank"}

</div>

Upgrade Proposal: v0.2.17

The v0.2.17 upgrade introduces decode-based Proof of Compute (PoC), which measures how fast hosts generate tokens. The first Confirmation PoC of each epoch runs a trial with a 256-token prompt followed by 256 decode steps. The results do not affect reward weights. Regular PoC continues to measure prompt processing (prefill). Switching regular PoC to decode requires a separate governance vote.

PoC validation. Only validators with voting power for a model in the stage snapshot can vote on participants' PoC results for that model. Each message can contain up to 128 votes. Each participant can report up to 256 ML node entries with positive weight per model.

PoC nonces. The API numbers nonces separately for each model so that work on one model no longer creates gaps in another model's sequence.

Fees. Contract and IBC transactions require at least 1,000 ngonka per gas. Each group has a separate limit of 10,000,000 gas per transaction and per block. IBC relayers must meet the new minimum gas price before the upgrade to avoid rejected transactions.

Registration. New participants must use a funded account and pay a one-time surcharge of 500,000 gas.

BLS key generation. Each dealer must provide a proof of knowledge for every commitment. Verifiers reject zero shares, and one faulty dealer can no longer invalidate a verifier's complaints about other dealers. These are partial fixes from the ongoing BLS audit. Further changes are expected in later upgrades.

Bridge transfers. Inbound transfers require approval from a majority of the remaining voting weight, with a minimum of one third of the epoch's starting weight. The upgrade voids untrusted records and rechecks pending transfers. Incident token distribution and bounty payments require separate votes.

Security. The upgrade includes the fixes from v0.2.16-post4 and v0.2.16-post5 and the December 2026 security updates for CometBFT, the Cosmos SDK and CosmWasm.

The description: <https://github.com/gonka-ai/gonka/blob/aa9093efd129af54ac4b0e5af9119c31ce46e833/proposals/governance-artifacts/update-v0.2.17/README.md> (sha256 e94fad44a775ae088e41ff55747c8f1eb11713b5811f4198cd4ea910e8423664)

---

## Final Tally


<div class="prop-tally">
  <div class="prop-tally-bar">
    <div class="prop-tally-yes" style="width:34.9%"></div>
    <div class="prop-tally-no" style="width:0.0%"></div>
    <div class="prop-tally-veto" style="width:0.0%"></div>
    <div class="prop-tally-abstain" style="width:0.0%"></div>
  </div>
  <div class="prop-tally-stats">
    <span class="prop-tally-yes-text">Yes <strong>100.0%</strong> (326,626)</span>
    <span class="prop-tally-no-text">No <strong>0.0%</strong> (0)</span>
    <span class="prop-tally-veto-text">Veto <strong>0.0%</strong> (0)</span>
    <span class="prop-tally-abstain-text">Abstain <strong>0.0%</strong> (0)</span>
    <span class="prop-tally-total-text">Total 326,626 votes</span>
    <span class="prop-tally-yes-text">✓ Turnout <strong>34.9%</strong> (326,626 / 935,079) · Quorum <strong>25%</strong> (233,769)</span>
  </div>
</div>



<h2 id="voters">Voters</h2>

<div class="prop-voters-wrap">
<table class="prop-voters">
<thead><tr><th>Voter</th><th>Vote</th></tr></thead>
<tbody>
<tr><td><a href="https://gonka.gg/address/gonka1qh2qe4y988c92wl6l3mn0xp9dvzvnavayy3k5f" target="_blank" class="prop-voter-addr">gonka1qh2qe4…yy3k5f</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1p2lhgng7tcqju7emk989s5fpdr7k2c3ek6h26m" target="_blank" class="prop-voter-addr">gonka1p2lhgn…k6h26m</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1rqm2u7lxzn7r68y0drcyhag6xnckpsnfmgd53t" target="_blank" class="prop-voter-addr">gonka1rqm2u7…mgd53t</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1ym3np7guxart483yfdxnlztuazx22cjt0e4a2p" target="_blank" class="prop-voter-addr">gonka1ym3np7…0e4a2p</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1nurzpppvn0lxg20v2c3gf8zfltpdpz599rggst" target="_blank" class="prop-voter-addr">gonka1nurzpp…9rggst</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka150qu674ny3qwr4uh9saxhglflaq4e0ph7fwfut" target="_blank" class="prop-voter-addr">gonka150qu67…7fwfut</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka147qfckm9hpdzd9dgfvfj2r5rsv0eeunj4gpvz8" target="_blank" class="prop-voter-addr">gonka147qfck…4gpvz8</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
</tbody>
</table>
</div>

---
## Messages

| # | Type |
| :- | :--- |
| 1 | `/cosmos.upgrade.v1beta1.MsgSoftwareUpgrade` |

<details class="prop-contracts" markdown="1">
<summary markdown="1">Contract Details</summary>

```json
[
  {
    "@type": "/cosmos.upgrade.v1beta1.MsgSoftwareUpgrade",
    "authority": "gonka10d07y265gmmuvt4z0w9aw880jnsr700j2h5m33",
    "plan": {
      "name": "v0.2.17",
      "time": "0001-01-01T00:00:00Z",
      "height": "7585000",
      "info": "{\n    \"binaries\": {\n        \"linux/amd64\": \"https://github.com/gonka-ai/gonka/releases/download/release%2Fv0.2.17/inferenced-amd64.zip?checksum=sha256:72d353f643c2c0638bc5fd367d9149802b979aca88f4029a3fb5279412fcf3ff\"\n    },\n    \"api_binaries\": {\n        \"linux/amd64\": \"https://github.com/gonka-ai/gonka/releases/download/release%2Fv0.2.17/decentralized-api-amd64.zip?checksum=sha256:cde958ee564c0cce3ec5f3ca113896575589e8ea862a54c80a87a1d037001a78\"\n    }\n}",
      "upgraded_client_state": null
    }
  }
]
```

</details>
