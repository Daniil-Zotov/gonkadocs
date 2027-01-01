---
title: "#2610 — How long a PoC stage really is: last commit after 176-189 s, early check at block 12"
source: https://github.com/gonka-ai/gonka/discussions/2610
discussion_number: 2610
category: show-and-tell
synced_at: 2027-01-01T22:08:37Z
---

> 🔄 **Auto-sync:** from [Discussion #2610](https://github.com/gonka-ai/gonka/discussions/2610) every hour. 

# How long a PoC stage really is: last commit after 176-189 s, early check at block 12

**Автор:** [@redstartechno](https://github.com/redstartechno) · **Категория:** :raised_hands: Show and Tell · **Создано:** 2026-12-27 18:17 UTC · **Обновлено:** 2026-12-27 18:39 UTC

---

## 📝 Описание

When we tuned a node for decode PoC, we first assumed that a stage gives 35 blocks x 5.4 s = 189 s of mining. That is too long, and it misses a second check early in the stage. Here is what we found in the code and on chain, in case it helps other hosts.

## Two moments decide

**1. The last commit.** `poc_exchange_duration` is 0, so there is no extra time after mining. A commit counts only if it is inside one of these blocks:

| Stage | Last block that accepts a commit | Shortest | Median | Longest |
|---|---|---:|---:|---:|
| Confirmation PoC (24 rounds) | start + 34 | 176.1 s | 178.8 s | 184.5 s |
| Regular PoC (11 rounds) | start + 35 | 182.3 s | 186.4 s | 189.4 s |

Measured from public block headers, epochs 492-502. Seconds count from the header of the first block after the start height, because our engine started at that moment in three of our own stages (November, v0.2.16).

Code: `GetExchangeEnd` in `confirmation_poc_event.go`, `GetPoCExchangeDeadline` in `epoch_params.go`.

**2. The early check at block 12.** Validators compare how many nonces a host had on chain at block start + 12 (a third of the stage) with its final count (`decentralized-api/poc/early_guard.go`). Block 12 came 58.5-64.2 s after the start (35 stages, median 59.6 s).

- The share must be at least half of the network's weighted median for that model. The guard is on by default and enforcing, in v0.2.17 and on the v0.2.18 branch.
- One miss is forgiven. The second miss is a "no" vote, unless the host passed a confirmation PoC in between. Passing a regular PoC does not clear the first miss.

## Why this matters more for decode

A decode nonce needs 256 steps, so nonces arrive in waves, and the first wave can land close to block 12. In the 11 decode trial rounds of epochs 492-502, the DeepSeek hosts had 16-28 % of their nonces on chain at block 12. The limit was about 10-14 % (we weighted the median by nonce count, not by voting power, so this is approximate).

More nonces at once gives a later first wave. In one of our offline tests, a node that started everything at once would have had 2.4 % at block 12, which is a miss, although its final count was high.

## Commits arrive late

Two timers sit between a finished nonce and the chain, 5 s each by default:

- MLNode to API: `POC_CALLBACK_INTERVAL_SEC`
- API to chain: `poc_commit_interval_seconds` (env `DAPI_TX_BATCHING__POC_COMMIT_INTERVAL_SECONDS`)

In 14 of 73 host records from the decode trial rounds, the newest commit at block 12 was from block 11 or earlier. In 13 of 73, the last commit was not in the last possible block.

In one offline run with the default callback interval, about 4 % of the nonces that were finished in time reached the API too late. With `POC_CALLBACK_INTERVAL_SEC=1` this loss was gone. We have not tested the second timer at 1 s on mainnet; the local test network uses 1.

**Added 2026-12-27:** on the v0.2.18 branch the API also sends a commit at every new block, so the second delay gets shorter there (`proposals/poc/dev/commit-timing.md`). The numbers above are from v0.2.17.

## What we would check on a node

- Plan for about 174 s of mining, not 189 s: the shortest stage minus 2 s for sending.
- Look at the share on chain at block 12, not only at the final count.
- Do not start nonces that cannot finish. They only slow down the last wave.

## Questions for maintainers

1. Could the real deadline and the block-12 check be added to `docs/mlnode-configs.md`?
2. The one-third point and the factor 0.5 come from the time before decode. Are they meant to stay the same when `poc_scheme` switches to DECODE?
3. We found no check for `tracking` in the API's guard code. So a miss in a decode trial round seems to count towards the two misses, even though the trial does not cut weight. Is that intended?

## Limits

This comes from reading the code, public blocks, and offline tests on one host (2x RTX PRO 6000). Block times change, so please measure again before you rely on the exact seconds.

