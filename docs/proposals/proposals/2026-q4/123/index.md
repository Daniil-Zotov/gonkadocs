---
title: "#123 – Approve devshard v6.1 alongside v6"
description: "Devshard v6.1 introduces a new inference validation method. If approved, v6.1 will run alongside v6, which remains the primary version. The proposal also removes v4.1 and v4.2 from the approved list."
template: proposals-proposals-main.html
---

# #123 – Approve devshard v6.1 alongside v6

<div class="prop-detail-header" markdown="1">

<div class="prop-badge-row"><span class="prop-badge prop-voting">Voting</span><span class="prop-vote-countdown prop-vote-countdown-detail" data-deadline="2026-12-11T16:30:20.981513524Z"></span></div>

**Proposal ID:** `123`

**Type:** Delete Devshard Approved Version, Put Devshard Approved Version

**Submit:** 2026-12-09 16:30 UTC

**Voting:** 2026-12-09 16:30 UTC → 2026-12-11 16:30 UTC

**Proposer:** [`gonka18vmr86x9pjmldpckswsfc6lpvapm6u7zm47cn2`](https://gonka.gg/address/gonka18vmr86x9pjmldpckswsfc6lpvapm6u7zm47cn2){:target="_blank"}

**Metadata:** [https://github.com/gonka-ai/gonka/blob/1611d0b76fdeef0f0c84bd40767ce0b605decbd1/proposals/governance-artifacts/update-v0.2.16-devshard-v6.1/README.md](https://github.com/gonka-ai/gonka/blob/1611d0b76fdeef0f0c84bd40767ce0b605decbd1/proposals/governance-artifacts/update-v0.2.16-devshard-v6.1/README.md)



[View on gonka.gg](https://gonka.gg/network/proposals/123){:target="_blank"}

</div>

Devshard v6.1 introduces a new inference validation method. If approved, v6.1 will run alongside v6, which remains the primary version. The proposal also removes v4.1 and v4.2 from the approved list.

---

## Final Tally


<div class="prop-tally">
  <div class="prop-tally-bar">
    <div class="prop-tally-yes" style="width:35.0%"></div>
    <div class="prop-tally-no" style="width:0.0%"></div>
    <div class="prop-tally-veto" style="width:0.0%"></div>
    <div class="prop-tally-abstain" style="width:0.0%"></div>
  </div>
  <div class="prop-tally-stats">
    <span class="prop-tally-yes-text">Yes <strong>100.0%</strong> (466,453)</span>
    <span class="prop-tally-no-text">No <strong>0.0%</strong> (0)</span>
    <span class="prop-tally-veto-text">Veto <strong>0.0%</strong> (0)</span>
    <span class="prop-tally-abstain-text">Abstain <strong>0.0%</strong> (0)</span>
    <span class="prop-tally-total-text">Total 466,453 votes</span>
    <span class="prop-tally-yes-text">✓ Turnout <strong>35.0%</strong> (466,453 / 1,331,048) · Quorum <strong>25%</strong> (332,762)</span>
  </div>
</div>



<h2 id="voters">Voters</h2>

<div class="prop-voters-wrap">
<table class="prop-voters">
<thead><tr><th>Voter</th><th>Vote</th></tr></thead>
<tbody>
<tr><td><a href="https://gonka.gg/address/gonka1p2lhgng7tcqju7emk989s5fpdr7k2c3ek6h26m" target="_blank" class="prop-voter-addr">gonka1p2lhgn…k6h26m</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1ym3np7guxart483yfdxnlztuazx22cjt0e4a2p" target="_blank" class="prop-voter-addr">gonka1ym3np7…0e4a2p</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1g0guvdkl08x58lv0xemjeejfakc89ttwex0gz9" target="_blank" class="prop-voter-addr">gonka1g0guvd…ex0gz9</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1nurzpppvn0lxg20v2c3gf8zfltpdpz599rggst" target="_blank" class="prop-voter-addr">gonka1nurzpp…9rggst</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka147qfckm9hpdzd9dgfvfj2r5rsv0eeunj4gpvz8" target="_blank" class="prop-voter-addr">gonka147qfck…4gpvz8</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
</tbody>
</table>
</div>

---
## Messages

| # | Type |
| :- | :--- |
| 1 | `/inference.inference.MsgDeleteDevshardApprovedVersion` |
| 2 | `/inference.inference.MsgDeleteDevshardApprovedVersion` |
| 3 | `/inference.inference.MsgPutDevshardApprovedVersion` |

<details class="prop-contracts" markdown="1">
<summary markdown="1">Contract Details</summary>

```json
[
  {
    "@type": "/inference.inference.MsgDeleteDevshardApprovedVersion",
    "authority": "gonka10d07y265gmmuvt4z0w9aw880jnsr700j2h5m33",
    "name": "v4.1"
  },
  {
    "@type": "/inference.inference.MsgDeleteDevshardApprovedVersion",
    "authority": "gonka10d07y265gmmuvt4z0w9aw880jnsr700j2h5m33",
    "name": "v4.2"
  },
  {
    "@type": "/inference.inference.MsgPutDevshardApprovedVersion",
    "authority": "gonka10d07y265gmmuvt4z0w9aw880jnsr700j2h5m33",
    "version": {
      "name": "v6.1",
      "binary": "https://github.com/gonka-ai/gonka/releases/download/devshard%2Fv6.1.0/devshardd.zip",
      "sha256": "d1bf9646d4dd2cec696eafd769adbe74de4e1a67da05dd9023a163004efeab4f"
    }
  }
]
```

</details>
