---
title: "#2656 — Proposal: scheduled MiniMax-M2.7 coefficient ramp and network exit"
source: https://github.com/gonka-ai/gonka/discussions/2656
discussion_number: 2656
category: protocol-improvements
synced_at: 2027-01-02T11:18:20Z
---

> 🔄 **Auto-sync:** from [Discussion #2656](https://github.com/gonka-ai/gonka/discussions/2656) every hour. 

# Proposal: scheduled MiniMax-M2.7 coefficient ramp and network exit

**Автор:** [@Aktum1](https://github.com/Aktum1) · **Категория:** :gear: Protocol Improvements · **Создано:** 2027-01-01 09:58 UTC · **Обновлено:** 2027-01-01 09:58 UTC

---

## 📝 Описание

## Problem

MiniMaxAI/MiniMax-M2.7 currently takes most of the epoch reward while serving a minority of inference. The adaptive coefficient controller cannot wind this model down: `coeff_min` and `coeff_max` are pinned at 0.3024, the controller can move a base by at most 5% per epoch, and a zero coefficient is rejected.

The ranking inference table does not count unique end users. It counts hosts, requests, tokens and rewards. Last complete cached epoch with a full window is 499 (`https://ranking.mygonka.com/inference`, epoch 499). Live epoch at the time of writing is 507. Later cached epochs are missing or much smaller, and epoch 506 returned a source error.

Summary table, epoch 499:

| Model | Requests | Tokens | Token share | Weight share |
| --- | ---: | ---: | ---: | ---: |
| MiniMaxAI/MiniMax-M2.7 | 917,591 | 10,857,758,473 | 14.63% | 83.94% |
| deepseek-ai/DeepSeek-V4-Flash-0731 | 5,630,800 | 52,972,788,342 | 71.38% | 12.76% |
| zai-org/GLM-5.3-Flash | 732,633 | 10,385,008,251 | 13.99% | 3.31% |

Host table, same epoch, different gonka.gg source: 22 acting hosts. MiniMax is served by 20 hosts, 9 of them MiniMax-only. MiniMax accounts for 351,499 requests, 6.35B tokens and 81.25% of rewarded coins. Settlements for that epoch were not finalized. The two ranking sources differ; both show the same imbalance: MiniMax holds most of the weight and reward with a minority of tokens.

## Proposal

Add `poc_params.model_exit_schedules`. One governance params vote stores a schedule. At each PoC start the chain lowers the pinned coefficient by `1/steps` of the snapshot and redistributes the freed target share to the remaining models. When the next step would be zero, the chain removes the model from the PoC list and deletes the governance model. A zero coefficient is never stored.

The upgrade writes an empty schedule list and does not start the MiniMax wind-down. After the upgrade, a later params vote can start MiniMax with `steps = 10`, `start_epoch = 0`, and `replacement_initial_model_id = deepseek-ai/DeepSeek-V4-Flash-0731`. From 0.3024 the ten PoC starts are 0.27216, 0.24192, 0.21168, 0.18144, 0.15120, 0.12096, 0.09072, 0.06048, 0.03024, then exit.

During the ramp, MiniMax weight falls with the coefficient, so its reward share moves to DeepSeek and GLM. After exit, MiniMax weight is zero and the former MiniMax reward goes to the remaining models by their PoC weight. Hosts keep serving MiniMax during the ramp and must remove it from node configs before the exit epoch. Users of MiniMax have those epochs to move to a remaining model.

Spec: `proposals/model-exit/README.md`.

## Compatibility

This adds a protobuf field and a params migration. The live network stays unchanged until governance stores a schedule. Open PR #2475 would add MiniMax-M3.1; this proposal is about retiring MiniMax-M2.7 and does not add a replacement model.

