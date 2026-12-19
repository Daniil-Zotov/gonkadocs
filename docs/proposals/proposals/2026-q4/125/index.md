---
title: "#125 – Epoch 481 restitution: rewards lost to the HTTP flood during confirmation PoC"
description: "Epoch 481 restitution

WHAT HAPPENED
On 2026-12-07 at 13:25 UTC an HTTP flood on /v1/poc/proofs hit public API ports in the same minute confirmation-PoC event 3 started (trigger block 7426087). Five m"
template: proposals-proposals-main.html
---

# #125 – Epoch 481 restitution: rewards lost to the HTTP flood during confirmation PoC

<div class="prop-detail-header" markdown="1">

<div class="prop-badge-row"><span class="prop-badge prop-voting">Voting</span><span class="prop-vote-countdown prop-vote-countdown-detail" data-deadline="2026-12-19T13:19:55.987261539Z"></span></div>

**Proposal ID:** `125`

**Type:** Batch Transfer With Vesting

**Submit:** 2026-12-17 13:19 UTC

**Voting:** 2026-12-17 13:19 UTC → 2026-12-19 13:19 UTC

**Proposer:** [`gonka1n5s55fj0stwuku5a0ar5zcfzs6u5zpyeevtpyz`](https://gonka.gg/address/gonka1n5s55fj0stwuku5a0ar5zcfzs6u5zpyeevtpyz){:target="_blank"}

**Metadata:** [https://pastebin.com/ZjT58fg0](https://pastebin.com/ZjT58fg0)

<div class="prop-funding-line prop-funding-line-voting">87,923 GNK · Gov Module</div>


[View on gonka.gg](https://gonka.gg/network/proposals/125){:target="_blank"}

</div>

Epoch 481 restitution

WHAT HAPPENED
On 2026-12-07 at 13:25 UTC an HTTP flood on /v1/poc/proofs hit public API ports in the same minute confirmation-PoC event 3 started (trigger block 7426087). Five members were set INACTIVE at block 7426368. In total, ten of the 27 members received no epoch-481 reward. The unpaid shares went to the gov module.

WHAT THIS PROPOSAL DOES
Pays 87,923.33 GNK from the gov module to 13 recipients, vested over 180 epochs. This is part of the 149,950.92 GNK of epoch-481 rewards that went to the gov module. No other member's result changes.

WHO IS PAID
- 2 participants with a confirmed attack (operated by the authors of this proposal): 58,439.25 GNK
- 8 other members with zero epoch-481 reward: 28,036.09 GNK
- 3 members who lost PoC-delegation shares from unpaid members: 1,447.98 GNK

PLEASE NOTE
We can confirm the attack only on our own two participants. Seven recipients (28,023.97 GNK) missed more than 10% of their inference requests and would have received 0 under the normal downtime rule; one of them was also set INACTIVE before the flood. This proposal deliberately waives that rule for them, to restore the epoch for every member that lost income rather than judge each case.

HOW IT WAS CALCULATED
With the chain's own settlement formula. Run on the epoch-481 inputs, it reproduces the actual payout of all 27 members to the ngonka. Earlier restitution proposals #32, #67 and #110 used the same payout mechanism.

Full calculation, evidence and all 13 amounts: <https://pastebin.com/ZjT58fg0>
(sha256 of the raw paste: dac730c64c49a90ba95e53d1906328ff188ef78298feafc96a77cf13161b3fb2)

---

## Final Tally


<div class="prop-tally">
  <div class="prop-tally-bar">
    <div class="prop-tally-yes" style="width:7.5%"></div>
    <div class="prop-tally-no" style="width:0.0%"></div>
    <div class="prop-tally-veto" style="width:16.7%"></div>
    <div class="prop-tally-abstain" style="width:0.0%"></div>
  </div>
  <div class="prop-tally-stats">
    <span class="prop-tally-yes-text">Yes <strong>31.1%</strong> (129,018)</span>
    <span class="prop-tally-no-text">No <strong>0.0%</strong> (0)</span>
    <span class="prop-tally-veto-text">Veto <strong>68.9%</strong> (286,350)</span>
    <span class="prop-tally-abstain-text">Abstain <strong>0.0%</strong> (0)</span>
    <span class="prop-tally-total-text">Total 415,368 votes</span>
    <span class="prop-tally-veto-text">✗ Turnout <strong>24.3%</strong> (415,368 / 1,712,434) · Quorum <strong>25%</strong> (428,108)</span>
  </div>
</div>



<h2 id="voters">Voters</h2>

<div class="prop-voters-wrap">
<table class="prop-voters">
<thead><tr><th>Voter</th><th>Vote</th></tr></thead>
<tbody>
<tr><td><a href="https://gonka.gg/address/gonka1rqm2u7lxzn7r68y0drcyhag6xnckpsnfmgd53t" target="_blank" class="prop-voter-addr">gonka1rqm2u7…mgd53t</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1g0guvdkl08x58lv0xemjeejfakc89ttwex0gz9" target="_blank" class="prop-voter-addr">gonka1g0guvd…ex0gz9</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1nurzpppvn0lxg20v2c3gf8zfltpdpz599rggst" target="_blank" class="prop-voter-addr">gonka1nurzpp…9rggst</a></td><td><span class="prop-voter-option prop-vote-veto">No_With_Veto 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka147qfckm9hpdzd9dgfvfj2r5rsv0eeunj4gpvz8" target="_blank" class="prop-voter-addr">gonka147qfck…4gpvz8</a></td><td><span class="prop-voter-option prop-vote-veto">No_With_Veto 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1h4dwny80l64ckjuum6lwqnyutnakk4q83v7pfs" target="_blank" class="prop-voter-addr">gonka1h4dwny…3v7pfs</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1u7s3mpw4654l30vwzlzsxkhfrmscl6p4p80asy" target="_blank" class="prop-voter-addr">gonka1u7s3mp…p80asy</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
</tbody>
</table>
</div>

---
## Messages

| # | Type |
| :- | :--- |
| 1 | `/inference.streamvesting.MsgBatchTransferWithVesting` |

<details class="prop-contracts" markdown="1">
<summary markdown="1">Contract Details</summary>

```json
[
  {
    "@type": "/inference.streamvesting.MsgBatchTransferWithVesting",
    "sender": "gonka10d07y265gmmuvt4z0w9aw880jnsr700j2h5m33",
    "outputs": [
      {
        "recipient": "gonka1u7s3mpw4654l30vwzlzsxkhfrmscl6p4p80asy",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "36507244639583"
          }
        ]
      },
      {
        "recipient": "gonka1sk6fh7mm74w6hn5wq0667zca00lt3cpr7pfvyv",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "21932005164457"
          }
        ]
      },
      {
        "recipient": "gonka1zvxg6dnqdukvdznjwhpjpt5fzzuzrumh4v49fm",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "6438697626762"
          }
        ]
      },
      {
        "recipient": "gonka1kvmerzu64094dt9t62ea0cp75larh39ulzldum",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "3798501120650"
          }
        ]
      },
      {
        "recipient": "gonka134v38qkpc54un3uxftl7fqszj7gtd0mkxkvu25",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "3639161040090"
          }
        ]
      },
      {
        "recipient": "gonka18pftj32s3zx2t930l5y3vwzm9fvvt0pqu39p7r",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "12127702937"
          }
        ]
      },
      {
        "recipient": "gonka16dgkvx7mh609ntkzknckwaskgq9lcdp86j0skk",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "6289522921329"
          }
        ]
      },
      {
        "recipient": "gonka12jurnq3mlwgnfd7ssrmr9p9nl3dltfc9rcu3rp",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "5107431886828"
          }
        ]
      },
      {
        "recipient": "gonka1al62tfyd6xud4hr25zxwcx78rapwhx5gjz0qxy",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "1521859823720"
          }
        ]
      },
      {
        "recipient": "gonka1vdmxnx8efq55un7tsqegjnmc6rh7rt7u4904vl",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "1228792213274"
          }
        ]
      },
      {
        "recipient": "gonka1y2a9p56kv044327uycmqdexl7zs82fs5ryv5le",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "799093233949"
          }
        ]
      },
      {
        "recipient": "gonka1nurzpppvn0lxg20v2c3gf8zfltpdpz599rggst",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "512478896626"
          }
        ]
      },
      {
        "recipient": "gonka1kx9mca3xm8u8ypzfuhmxey66u0ufxhs7nm6wc5",
        "amount": [
          {
            "denom": "ngonka",
            "amount": "136408842220"
          }
        ]
      }
    ],
    "vesting_epochs": "180"
  }
]
```

</details>
