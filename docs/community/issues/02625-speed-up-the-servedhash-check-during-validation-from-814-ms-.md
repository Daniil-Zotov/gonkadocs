---
title: "#2625 — Speed up the ServedHash check during validation: from 8–14 ms to under 1 ms per answer"
source: https://github.com/gonka-ai/gonka/issues/2625
issue_number: 2625
synced_at: 2026-12-28T22:42:35Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Speed up the ServedHash check during validation: from 8–14 ms to under 1 ms per answer
    <span class="issues-number">#2625</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-28 15:09 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-28 15:09 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

A host that validates an answer fetches the stored record and checks two hashes the executor signed: `ResponseHash` of the full record and `ServedHash` of the same record without `logprobs`. To rebuild the second view, `verifyFetchedPayloadHashes` calls `StripForGateway`. It decodes every frame that carries `logprobs`, drops the field and encodes the frame again. On live answers the whole hash check takes 7.7 to 14.4 ms on average, depending on the model, and almost all of it goes into this rebuild. Cutting `logprobs` out of the stored text gives the same bytes and brings the check under 1 ms for all three models.

## Motivation

Every validation runs this check on the validating host's CPU. The bytes it rebuilds are already in the record. The executor encodes both versions of a frame from the same decoded object, so removing `logprobs` from the text of the full record leaves exactly the bytes that went into `ServedHash`.

## Impact

- Affected components: devshard host (validation), `common/completionapi`.
- Who is impacted: hosts that validate inferences.
- Which metric is expected to improve and how much: time of `verifyFetchedPayloadHashes` per answer, on one thread:

| Model | Answers | Mean length, tokens | Now | Cutting `logprobs` from the text |
|---|---:|---:|---:|---:|
| DeepSeek-V4-Flash | 238 | 678 | 14.4 ms | 0.8 ms |
| MiniMax-M2.7 | 96 | 407 | 10.9 ms | 0.5 ms |
| GLM-5.3-Flash | 66 | 332 | 7.7 ms | 0.4 ms |

## Detailed description

- I measured `verifyFetchedPayloadHashes` on 400 live answers, 3 to 1000 tokens long, and took the median of three rounds.
- On those 400 answers and 427 more from test runs, the text with `logprobs` cut out matched the output of `StripForGateway` byte for byte in all 827.
- Only the hash check gets faster. Fetching the record, decoding the answer for validation and the replay on the ML node cost the same as before.

## Expected outcome

- The validator first cuts whole `logprobs` fields out of a stored stream and compares the hash of what is left with `ServedHash`. If the text can't be cut cleanly or the hash doesn't match, `StripForGateway` runs and decides, as it does now.
- Nothing that is signed, sent or stored changes format. The executor and the gateway stay as they are.

## Proposed approach

- Cut a field only where the exact text `\"logprobs\":` (the key as it appears inside a stored event string) follows `{` or `,` and its value is an object or `null`. If anything else turns up, skip the fast path for the whole record. Only stream records take this path, and it reads the text once.
- Alternative considered: changing what the executor signs. I kept the executor as it is, so the signed bytes stay the same and hosts can upgrade one at a time.

Related: #1714 (the proposal that added `ServedHash`)

Fix: #2618

</div>

---

> 🔄 **Auto-synced** from [Issue #2625](https://github.com/gonka-ai/gonka/issues/2625) every hour.
