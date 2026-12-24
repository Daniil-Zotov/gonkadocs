---
title: "#2477 — [BUG] devshard v7: a host gets misses for nonces the gateway skipped and never sent to it"
source: https://github.com/gonka-ai/gonka/issues/2477
issue_number: 2477
synced_at: 2026-12-24T03:27:50Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] devshard v7: a host gets misses for nonces the gateway skipped and never sent to it
    <span class="issues-number">#2477</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-17 13:52 UTC</span>
    <span class="issues-meta-item">1 comment</span>
    <span class="issues-meta-item">Updated 2026-12-17 19:14 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary
In a devshard escrow every nonce belongs to one host. When the gateway does not want to use that host right now, it skips the nonce: it records the start in the escrow but sends the host nothing. On `devshard/v7` the host can get a miss for such a nonce when the escrow settles. Enough misses cost it the reward for the epoch.

## Motivation
Gateways skip a lot of nonces. The accounting on [tracker.gonka.pro](https://tracker.gonka.pro/) shows 50–75% of them skipped in epochs 484–491.

Mainnet runs v6.1 now and ran v6 before it. Neither version gives a host a miss for a skipped nonce. Their gateway calls a vote only on requests it really sent, so a skipped nonce stays open until settlement. Settlement then closes it as served work and pays the host the tokens reserved for it.

On v7 the gateway has to close every unfinished request before settlement, and skipped nonces get on that list by mistake. The gateway calls a vote on each of them, and the vote ends in a miss.

## Impact
- Who is affected: hosts the gateway skips. It skips a host during a confirmation PoC, after a series of failures, or when the host is not on its trusted list.
- Network-wide or limited: any v7 escrow where a skipped nonce is more than five minutes past its refusal deadline (60 seconds on mainnet) at settlement.
- Likelihood: common.
- Affected components: `devshard/cmd/gateway`, `devshard/user`.

This is how mainnet epochs 484–491 would have ended if every skipped nonce had counted as a miss. I counted only the nonces that the chain uses for the reward.

| Epoch | Nonces | Real misses | Skipped | Network average | Limit | Hosts that lose the reward | Reward lost |
|---|---|---|---|---|---|---|---|
| 484–489 | 0 | 0 | 0 | – | – | 0 | 0 |
| 490 | 81,942 | 358 | 10,601 | 13.3% | 20% | 7 of 10 | at least 33,536 GNK |
| 491 | 581,726 | 9,734 | 88,860 | 16.9% | 20% | 7 of 11 | at least 17,830 GNK |
| **Total** | **663,668** | **10,092** | **99,461** | | | **8 different hosts** | **at least 51,366 GNK** |

The first row is zero because in those epochs every escrow settled after its epoch had closed, and the chain does not use late escrows for the reward.

The chain decides who loses the reward in three steps (`getDynamicP0`, `MissedStatTest`):

1. It takes the network average: all misses in the epoch divided by all nonces.
2. It adds 2 percentage points and rounds up to 10, 20, 30, 40 or 50%. That is the limit. If the limit comes out at 50% (an average above 38%), the chain punishes nobody in that epoch, not even hosts that really fail.
3. A host over the limit loses its whole reward. With more than 990 nonces, the number of misses allowed is nonces × limit. With fewer, the chain uses a table that allows a few more.

Epoch 490, limit 20%:

| Host | Nonces | Real misses | Skipped | Misses + skipped | Misses allowed | Reward | Reward paid, GNK | Reward lost, GNK |
|---|---|---|---|---|---|---|---|---|
| …nj4gpvz8 | 34,648 | 44 | 133 | 177 (1%) | 6,929 | keeps it | 33,041 | – |
| …599rggst | 32,528 | 110 | 1,328 | 1,438 (4%) | 6,505 | keeps it | 32,513 | – |
| …s7nm6wc5 | 7,101 | 62 | 3,004 | 3,066 (43%) | 1,420 | loses it | 9,547 | 9,547 |
| …p4p80asy | 2,658 | 0 | 2,234 | 2,234 (84%) | 531 | loses it | 7,012 | 7,012 |
| …mh4v49fm | 1,995 | 0 | 1,670 | 1,670 (84%) | 399 | loses it | 6,295 | 6,295 |
| …nfmgd53t | 1,001 | 142 | 504 | 646 (65%) | 200 | already lost (real misses) | 0 | – |
| …s5ryv5le | 891 | 0 | 769 | 769 (86%) | 197 | loses it | not claimed yet | not known yet |
| …ph7fwfut | 545 | 0 | 491 | 491 (90%) | 123 | loses it | 8,470 | 8,470 |
| …gdy552cp | 374 | 0 | 305 | 305 (82%) | 86 | loses it | 1,273 | 1,273 |
| …jt0e4a2p | 201 | 0 | 163 | 163 (81%) | 49 | loses it | 939 | 939 |
| **Total** | **81,942** | **358** | **10,601** | **10,959 (13%)** | | **7 of 10 lose it** | **99,090** | **at least 33,536** |

Epoch 491, limit 20%:

| Host | Nonces | Real misses | Skipped | Misses + skipped | Misses allowed | Reward | Reward paid, GNK | Reward lost, GNK |
|---|---|---|---|---|---|---|---|---|
| …nj4gpvz8 | 235,742 | 1,328 | 11,185 | 12,513 (5%) | 47,148 | keeps it | 22,823 | – |
| …599rggst | 223,763 | 447 | 9,102 | 9,549 (4%) | 44,752 | keeps it | 19,455 | – |
| …s7nm6wc5 | 35,324 | 671 | 2,143 | 2,814 (8%) | 7,064 | keeps it | 7,869 | – |
| …p4p80asy | 22,807 | 3 | 21,506 | 21,509 (94%) | 4,561 | loses it | 11,659 | 11,659 |
| …nfmgd53t | 19,933 | 7,281 | 3,975 | 11,256 (56%) | 3,986 | already lost (real misses) | 0 | – |
| …mh4v49fm | 14,929 | 3 | 13,874 | 13,877 (93%) | 2,985 | loses it | 3,574 | 3,574 |
| …gdy552cp | 11,125 | 1 | 10,229 | 10,230 (92%) | 2,225 | loses it | 1,241 | 1,241 |
| …s5ryv5le | 9,727 | 0 | 9,113 | 9,113 (94%) | 1,945 | loses it | 614 | 614 |
| …jt0e4a2p | 3,597 | 0 | 3,304 | 3,304 (92%) | 719 | loses it | 742 | 742 |
| …ph7fwfut | 3,422 | 0 | 3,183 | 3,183 (93%) | 684 | loses it | not claimed yet | not known yet |
| …pqu39p7r | 1,357 | 0 | 1,246 | 1,246 (92%) | 271 | loses it | not claimed yet | not known yet |
| **Total** | **581,726** | **9,734** | **88,860** | **98,594 (17%)** | | **7 of 11 lose it** | **67,977** | **at least 17,830** |

The network average stays low because the two largest hosts have about 80% of the nonces and were rarely skipped. The same hosts lose the reward even if only a quarter of the skipped nonces become misses.

Nonces, misses and rewards come from the chain (`epoch_performance_summary`), skipped nonces from the gateway accounting on tracker.gonka.pro. In epoch 490, 32 of 156 escrows settled before the epoch closed; in epoch 491, 81 of 183. I left out four more that the tracker lists under epoch 490 (201925, 201968, 201973, 201979), because the chain did not count them for that epoch.

## Detailed description
On `devshard/v7` at c1a16d70b:

1. The gateway skips a nonce and passes it to the session with `probe = false`, like an ordinary request (`cmd/gateway/registry/session.go:282`). The session writes it to the journal of unfinished requests.
2. Before the escrow settles, the gateway calls a vote on every request still in that journal (`guardCompletion`, `user/completion.go:181`).
3. Once the nonce is five minutes past its refusal deadline, the verifiers vote for the timeout without asking the host. The host gets the miss.

Four PRs together led to this:

- #1921 added the journal and the vote. The old gateway passed skipped nonces with `probe = true`, which keeps them out of the journal.
- #2166 added the new gateway, which passes `false`. It did not use the journal yet, so this had no effect at the time.
- #2324 connected the journal to the new gateway.
- #2120 let verifiers vote without asking the host after those five minutes. Before #2120 they always asked, and a working host could clear itself.

The gateway docs say the opposite should happen. `cmd/gateway/docs/rules.md` says about a skipped nonce: "nothing was sent, so nothing is owed". The old gateway once charged hosts for skipped nonces too, and da9a69848 removed that on purpose.

### How to reproduce
Two gateway scenarios fail on c1a16d70b; the fix PR adds both. In the first, a confirmation PoC takes three hosts out and the gateway skips them. No request fails on these hosts, but each gets about 20 misses. In the second, a host goes offline and comes back. Three requests fail on it, and it gets 12–13 misses.

In one load test on v7, 245 of 261 skipped nonces became misses.

Related: #2107 reports one confirmation PoC in which 15 slots had 718–882 skipped nonces each. #2146 is a different case: there the requests did reach the host.

</div>

---

## 💬 Comments (1)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/qdanik">@qdanik</a></span>
    <span class="issues-meta-item">commented 2026-12-17 16:27 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>lets wait until the whole inference counting feature will be merged into devshard/v7 and then we will back to this issue</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2477](https://github.com/gonka-ai/gonka/issues/2477) every hour.
