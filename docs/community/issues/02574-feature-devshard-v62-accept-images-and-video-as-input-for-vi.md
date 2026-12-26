---
title: "#2574 — [FEATURE] devshard v6.2: accept images and video as input for vision language models (VLM)"
source: https://github.com/gonka-ai/gonka/issues/2574
issue_number: 2574
synced_at: 2026-12-26T01:20:03Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [FEATURE] devshard v6.2: accept images and video as input for vision language models (VLM)
    <span class="issues-number">#2574</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vbgd0">@vbgd0</a> opened 2026-12-23 16:21 UTC</span>
    <span class="issues-meta-item">3 comments</span>
    <span class="issues-meta-item">Updated 2026-12-24 20:07 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #a2eeef; color: #24292f; border-color: #a2eeef;">enhancement</span></div>
</div>

<div class="issues-content" markdown="1">
### Problem

Gonka accepts only text as input. Vision language models (VLM) also read images and video. `zai-org/GLM-5.3-Flash` is in the chain registry and can read images. A client cannot use this function through Gonka.

This request has the usual OpenAI format. The gateway refuses it with HTTP 400:

```json
{
  "model": "zai-org/GLM-5.3-Flash",
  "messages": [{
    "role": "user",
    "content": [
      { "type": "text", "text": "Describe this image." },
      { "type": "image_url", "image_url": { "url": "data:image/png;base64,..." } }
    ]
  }]
}
```

This issue continues #1026 and #1198. Those issues gave a proof of concept for the validation of image requests. The integration into the network is not done.

These parts of the system stop the input:

| Part | Current state |
| --- | --- |
| Gateway | The [message filter](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/devshard/cmd/devshardctl/messagevalidators/content.go#L67) refuses each content part that is not `text`. |
| Cost | [`input_length` is the number of bytes of the request](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/devshard/host/host.go#L2169-L2176). The escrow [reserves one token for each byte](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/devshard/state/machine.go#L57). An image of 1 MiB in base64 reserves approximately 1.4 million tokens. |
| Size limit | The gateway and the devshard transport accept a maximum of 10 MiB for each request. |
| Model list | The gateway shows `text->text` [for each model](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/devshard/cmd/devshardctl/gateway.go#L2584). |
| Chain registry | The [`Model` message](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/inference-chain/proto/inference/inference/model.proto#L8) has no field for the input types. |
| ML node presets | The GLM-5.3-Flash presets in `deploy/join` still have `--language-model-only`, the `decode-max` presets included. This flag stops image input. It was a workaround for decode PoC. The released MLNode 4.0.0-sigma5 does not need it. |
| Validation | The thresholds in #1026 are for a different model, an older engine and an older metric. There are no thresholds for images on GLM-5.3-Flash with the current validation. |

Two parts are ready:

- The executor keeps the content parts that are not text (#991).
- Decode PoC operates on models in multimodal mode (gonka-ai/gonka-vllm-plugins#32).

### Proposal

Release the VLM input as a separate devshard version, **devshard v6.2**. v6.2 is v6.1 with the changes in this issue. It has no other changes.

Start with GLM-5.3-Flash. Add the input types in two steps. Add `image_url` first. Add `video_url` after the image input is stable. Keep the OpenAI request format.

**Rules**

1. Accept media only as base64 `data:` URLs. Refuse `http://` and `https://` URLs in the gateway and in the host. The executor and the validator must read the same bytes. The ML node must not connect to external addresses.
2. Keep the full media in the request that the client signs. The prompt hash must include the media. The chain stores only hashes, as it does now.
3. Keep the input types of each model in one place. The gateway must refuse media for a model that reads only text.
4. Count the cost of an image in tokens, not in bytes.

**Tasks**

- [ ] **Validation.** Do this task first, because it can stop the project.
  - [ ] Measure honest hosts on different GPU types with image requests. Use GLM-5.3-Flash and the current validation.
  - [ ] Measure a quantized model and a smaller model in place of the correct model.
  - [ ] Set the thresholds, or show that the text thresholds are correct for images.
  - [ ] Make sure that the executor and the validator get the same `prompt_tokens` for the same image. The [current tolerance](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/common/validation/validation.go#L298-L303) is 3 tokens.
- [ ] **ML node.** Remove the old `--language-model-only` flag from the GLM-5.3-Flash presets. This needs no new image. Set the maximum number of images for each request. Pin the image processor version.
- [ ] **Host.** Examine the media before the host starts the request. Make sure that payload storage and payload retrieval operate with 10 MiB requests.
- [ ] **Gateway.** Accept `image_url` for models that read images. Do not change the media. Set limits for the number of images, the bytes and the resolution. Show the correct input types in the model list.
- [ ] **Host selection.** Send image requests only to hosts that accept images. A host with `--language-model-only` cannot run or validate them.
- [ ] **Cost.** Calculate the reservation from the image dimensions and the model rules. Replace the `TODO(vision-costs)` in [`common/completionapi/request.go`](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/common/completionapi/request.go#L134).
- [ ] **Safety.** Add the special-token filter for multimodal requests. Make sure that the engine has the fixes for the two CVEs in [`references.md`](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/docs/chat-api/references.md#security-advisories).
- [ ] **Tests and docs.** Add end-to-end tests with images. Update `docs/chat-api` and the FAQ.
- [ ] **Video.** Do the same tasks for `video_url`.

**Rejected alternatives**

- Remote media URLs. The content of a URL can change between the inference and the validation.
- A separate API for file uploads. It adds a second storage protocol, and the first version does not need it.

**Not in this issue**

- Image and video generation: #522 and [discussion #1155](https://github.com/gonka-ai/gonka/discussions/1155).
- Audio input: [discussion #1335](https://github.com/gonka-ai/gonka/discussions/1335).

**Done criteria**

- [ ] A client sends an image through the gateway and gets a correct answer, with and without `stream`.
- [ ] Validators accept the answers of honest hosts and refuse the answers of a quantized model.
- [ ] The reservation for an image request agrees with the tokens that the model counts.
- [ ] The gateway refuses a remote media URL, and an image for a text model, with HTTP 400.
- [ ] Text requests operate as before.

### Affected components

devshard host, devshard gateway, mlnode, testermint, deploy or release, docs

### Compatibility and upgrade impact

- Text requests do not change.
- devshard v6.2 operates beside v6.1. A new rule for the reservation changes the signed devshard state, so v6.2 has its own protocol version. v6.1 does not change.
- The network adds v6.2 to the list of approved devshard versions. This does not need a chain upgrade.
- v6.2 keeps the input types in the gateway configuration. A new field in the `Model` message needs a chain upgrade, so it is not part of v6.2.
- Hosts must update the presets and start vLLM again. The PoC artifacts of GLM-5.3-Flash stay compatible between the two modes from gonka-poc v0.2.1.

### Proposal discussion or external feedback

- [Discussion #944](https://github.com/gonka-ai/gonka/discussions/944): new modalities in Gonka.
- [Multimodal Devshard Inference Plan](https://github.com/gonka-ai/gonka/blob/9aeff3b59a91b958c59544fc102e13b02848be88/devshard/docs/multimodal-inference-plan.md): an earlier plan with 6 phases. It is not in `main`.
- Earlier work: #1026, #1198, #1150, gonka-ai/vllm#38.




</div>

---

## 💬 Comments (3)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/qdanik">@qdanik</a></span>
    <span class="issues-meta-item">commented 2026-12-23 16:25 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I'm keep working on it, lets discuss details in DM. </p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/vbgd0">@vbgd0</a></span>
    <span class="issues-meta-item">commented 2026-12-23 16:26 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Thank you so much, please share the PRs here for review after completion on your side</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/qdanik">@qdanik</a></span>
    <span class="issues-meta-item">commented 2026-12-24 20:07 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@vbgd0 https://github.com/gonka-ai/gonka/pull/2590 - draft is ready for review </p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2574](https://github.com/gonka-ai/gonka/issues/2574) every hour.
