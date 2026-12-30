---
title: "#2606 — Proposal: lend the DSpark draft's GPU memory to decode PoC, so faster chat does not cost weight"
source: https://github.com/gonka-ai/gonka/discussions/2606
discussion_number: 2606
category: protocol-improvements
synced_at: 2026-12-30T20:44:04Z
---

> 🔄 **Auto-sync:** from [Discussion #2606](https://github.com/gonka-ai/gonka/discussions/2606) every hour. 

# Proposal: lend the DSpark draft's GPU memory to decode PoC, so faster chat does not cost weight

**Автор:** [@redstartechno](https://github.com/redstartechno) · **Категория:** :gear: Protocol Improvements · **Создано:** 2026-12-27 07:18 UTC · **Обновлено:** 2026-12-27 18:17 UTC

---

## 📝 Описание

> **Correction, 2026-12-27** (the text below is unchanged)
>
> 1. **The 28 % is not a fixed cost of DSpark.** In a later offline build on the same cards, the nodes with and without DSpark mine about the same number of nonces per stage. So DSpark does not have to cost decode weight, and lending the draft's memory is only one possible way to get there. That build has not run on mainnet. We will wait for a real epoch before we claim more.
> 2. **189 s is too long for a stage.** In 24 real confirmation rounds the last commit had to be on chain after 176-184.5 s (https://github.com/gonka-ai/gonka/discussions/2610). With these times, the runs in the table give about 2,420 nonces on average without DSpark (between 2,090 and 2,440) and 1,770 with it. The gap for those two setups is then about 27 % on average.

## Summary

Decode PoC is meant to make the node that is best at PoC also the node that is best at inference. For DeepSeek-V4-Flash with DSpark it does the opposite. DSpark makes chat faster, but its draft weights take GPU memory that PoC could use for nonces, so a host earns more weight by switching DSpark off. On our cards the difference is 28 % of the weight.

The draft model is not used at all while a node mines. We propose that the engine gives its memory to PoC during mining and takes it back afterwards. The proof, the chain and the validation do not change.

## The problem

The stated goal ([docs/gonka_poc_decode.md](https://github.com/gonka-ai/gonka/blob/main/docs/gonka_poc_decode.md)) is that "a node cannot be fast at PoC and slow at inference". Issue #1200 says a host that optimizes for decode PoC "also optimizes it for inference".

DSpark breaks this rule, and it starts to break it with the switch to decode:

| | Prefill PoC | Decode PoC |
|---|---|---|
| Does DSpark cost weight? | No. [docs/release-candidate-gpu-profile.md](https://github.com/gonka-ai/gonka/blob/main/docs/release-candidate-gpu-profile.md): "neutral for PoC throughput" | **Yes.** Each nonce holds KV memory for 256 steps, so less memory means fewer nonces at once |

Speed does not count anywhere else either:

- Reward coins and devshard slots both follow PoC weight (`msg_server_create_devshard_escrow.go` samples slots by `ValidationWeights[].Weight`), so a faster host does not get more slots.
- The per-host epoch record on chain (`DevshardHostEpochStats`) holds misses, invalids, cost and validations. It has no speed field.

A rational host therefore runs the slower setup.

## Measurements

2x RTX PRO 6000 (96 GB each), tensor parallel 2, DeepSeek-V4-Flash-0731, 189 s of decode mining (35 blocks), offline MLNode based on `4.0.0-sigma5`. Both nodes use the same local patches, chunk size and memory share, and both pass the golden decode check. The node without DSpark uses the V1 runner; DSpark needs V2.

| | DSpark off | DSpark on | Difference |
|---|---:|---:|---:|
| KV memory per card | 13.2-13.4 GiB | 7.6-7.9 GiB | -41 % |
| Nonces at once | 610 | 350 | -43 % |
| **Nonces per stage** | **2,440** (4 runs) | **1,762 / 1,773** (2 runs) | **-28 %** |
| Golden decode check, mismatches of 200 | 0, 1 | 0, 3 | |
| Chat, 1 stream | 110 tok/s | 197-200 tok/s | +80 % |
| Chat, 16 streams, total | 667-672 tok/s | 716-761 tok/s | +7 to +14 % |

Larger GPUs should lose less, but probably not nothing. From your own documents:

- DSpark reduces KV capacity by 12.2 % on B200, 13.8 % on H200 and 16.9 % on B300 (`docs/release-candidate-gpu-profile.md`).
- On 2x H200, 6.7 GiB less KV memory cut decode mining from about 640 to 383 nonces/min ([docs/mlnode-configs.md](https://github.com/gonka-ai/gonka/blob/main/docs/mlnode-configs.md)). The draft takes about 5.2 GiB per card in our setup.

We have not measured decode PoC with DSpark on any of these GPUs.

What users gain is also in your table: 2.6x to 3.9x on 20K-45K sequential prompts and 1.4x to 2.1x on 45K prompts at concurrency 20. On 2K prompts at concurrency 30 it is 0.58x to 1.32x, so DSpark should stay the host's choice. The point is that this choice should depend on traffic, not on PoC weight.

## Proposal

**Lend the draft's memory to PoC during mining.** While a node mines, chat already gets 503 and nonces never use the draft, so its weights sit idle.

1. At boot, allocate the KV cache as large as it would be without DSpark. Place the draft weights inside the last part of it and mark those KV blocks as reserved. Keep a copy of the draft weights in host memory.
2. When mining starts, stop drafting and release the reserved blocks to PoC.
3. When mining stops and its blocks are free, copy the draft weights back to the same addresses, reserve the blocks again, and open chat.

The weights keep their addresses, so captured CUDA graphs should stay valid. Copying about 5 GiB back should take around a second or less over PCIe. Validation does not need the extra memory, so it stays as it is.

**What does not change:** the nonce computation, the artifacts, the thresholds, the chain and the coefficients. The proof already covers only the target model. A host can already mine with this memory today by not loading DSpark, so this gives nobody a new advantage.

**Expected result (estimate, not built):** about 13 GiB of KV per card on our node, so about 600 nonces at once and close to the 2,440 of the node without DSpark, with DSpark chat speed.

## What has to come first

DSpark needs the V2 runner, and decode PoC runs only on V1 today. When we enabled V2 and DSpark on the `4.0.0-sigma5` image, decode PoC crashed the engine.

We have a V2 port of the decode hooks that produces valid proofs (table above). It also suggests an answer to question 2 of our 11-05 comment on #2198, the batch-shape dependence reported in gonka-ai/vllm#115: on V2 a nonce row has to emit token 0, as V1 does. DeepSeek-V4's hash-routed layers choose experts by input token id, so any other emitted token changes the next step. This comes from reading the code and fits our results; we did not run a control with a different token.

gonka-ai/vllm#124 (enforced tokens on V2) is also needed, for validation votes.

## Alternatives we considered

- **Make the draft model part of the proof.** Every host would have to hold it, so leaving it out would bring nothing. But it changes the scheme and the golden references, and it moves weight away from GPUs with less memory.
- **Pay for measured serving speed.** This is the most direct fix, but the chain has no speed data, and timings reported by a gateway can be influenced by whoever runs it. It needs its own design. The existing `utilization_bonus_factor` is not a base for it: it is meant for high-demand models, the function returns 1.0, and #1835 proposes to deprecate it.
- **Limit nonces in flight.** Nobody can check this from outside the node.

## Limits of this evidence

- One host, one GPU type, offline node. Decode PoC with DSpark has not run on mainnet.
- Both nodes include local changes (packed KV layout, all nonces started together, a cutoff for nonces that cannot finish). Earlier builds showed a gap of 29 % with the stock KV layout on both nodes (1,645 against 1,165 nonces, prompt chunk 8192 against 4096) and 17 % with the packed layout only on the DSpark node (1,735 against 1,448).
- The two nodes also differ in the model runner (V1 without DSpark, V2 with it), so the table compares two complete setups, not DSpark alone.
- The chat numbers are short synthetic runs of 512 output tokens.

## Questions for maintainers

1. Do you agree that decode PoC should not reward switching speculative decoding off?
2. Would you accept decode hooks on V2, with V1 and no DSpark staying the default? We can open a PR.
3. Would you accept draft-memory lending in the engine, or do you prefer another way?
4. Could someone with H200, B200 or B300 run decode PoC with and without DSpark once V2 hooks exist? That would show how large the effect is across the network.
5. If possible, can this be settled before the governance proposal that switches `poc_scheme` to DECODE? After the switch, hosts will tune for it.

