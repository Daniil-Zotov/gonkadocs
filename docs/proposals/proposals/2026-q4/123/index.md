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
