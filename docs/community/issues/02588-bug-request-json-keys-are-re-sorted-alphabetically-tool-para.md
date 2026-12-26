---
title: "#2588 — [BUG] Request JSON keys are re-sorted alphabetically: tool parameters and response_format schemas reach the model in the wrong order"
source: https://github.com/gonka-ai/gonka/issues/2588
issue_number: 2588
synced_at: 2026-12-26T14:18:01Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] Request JSON keys are re-sorted alphabetically: tool parameters and response_format schemas reach the model in the wrong order
    <span class="issues-number">#2588</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/rdp4by">@rdp4by</a> opened 2026-12-24 12:32 UTC</span>
    <span class="issues-meta-item">3 comments</span>
    <span class="issues-meta-item">Updated 2026-12-26 08:10 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary
The gateway and the host both decode the chat request into a Go map and marshal it again. `encoding/json` sorts map keys, so nested objects lose the client's order. For `tools[].function.parameters.properties` and `response_format.json_schema.schema.properties` this order is visible to the model.

## Motivation
Property order is part of the prompt. A common structured-output pattern puts `reasoning` before `answer`, so that the model reasons first. Through Gonka the model writes `answer` first and commits to it before it reasons. MiniMax also checks parameter order in its official test of third-party deployments, and this check fails.

## Impact
- Who is affected: developers who send tools or a `response_format` JSON schema.
- Is the effect network-wide or limited: the code path is the same for every model and host. Tested through one broker (OpenBroker).
- Likelihood: common, whenever the client's keys are not already in alphabetical order.
- Affected components: devshard gateway, devshard host; validation replays the sorted prompt.

## Detailed description

### Where
main, 214728f71; the host path is the same in [devshard/v7](https://github.com/gonka-ai/gonka/blob/devshard/v7/common/completionapi/request.go).
- gateway: `devshard/cmd/devshardctl/request_filters_parameters.go` [L166](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/devshard/cmd/devshardctl/request_filters_parameters.go#L166), [L223](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/devshard/cmd/devshardctl/request_filters_parameters.go#L223)
- host: `common/completionapi/request.go` [L29](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/common/completionapi/request.go#L29), [L83](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/common/completionapi/request.go#L83)
- stored prompt, replayed by validators: `devshard/cmd/devshardd/inference/execute.go` [L65](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/devshard/cmd/devshardd/inference/execute.go#L65)

### Observed on 2026-12-24, through OpenBroker
1. Schema with `reasoning`, then `answer`: all 6 completed replies (DeepSeek 3, GLM 2, MiniMax 1) start with `answer`.
2. Tool with parameters `zeta, mike, alpha, kilo`: asked to list them in the original order, DeepSeek (3/3) and GLM (3/3) reply `alpha, kilo, mike, zeta`.
3. The parameter-order question (`scenario_check`) of [MiniMax-Provider-Verifier](https://github.com/MiniMax-AI/MiniMax-Provider-Verifier) fails 7 out of 7 times. MiniMax's own published M2.7 results pass it 10 out of 10. Their README lists alphabetical sorting of `parameters.properties` as a deployment problem.

### Reproduce
```bash
curl "$BASE_URL/chat/completions" -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" -d '{
  "model": "<model>",
  "messages": [{"role": "user", "content": "How much is 17*23? Think in `reasoning`, then give `answer`. Reply with JSON."}],
  "response_format": {"type": "json_schema", "json_schema": {"name": "r", "strict": true, "schema": {
    "type": "object",
    "properties": {"reasoning": {"type": "string"}, "answer": {"type": "integer"}},
    "required": ["reasoning", "answer"], "additionalProperties": false}}}
}'
```
Expected: `{"reasoning": ..., "answer": 391}`. Actual: `{"answer": 391, "reasoning": ...}`.

### Possible fix (not tested)
- Edit only the top-level fields that need it and keep nested values as raw bytes (e.g. `map[string]json.RawMessage`), in both the gateway and the host.
- Validators must replay the same order. Today the host stores the canonicalized (sorted) prompt, so fixing only the execution path would make executor and validator prompts differ. The original bytes could be stored instead, with [`validate.go` L163](https://github.com/gonka-ai/gonka/blob/214728f71a1b9040a55d124f2534df4ab24b9e36/devshard/cmd/devshardd/inference/validate.go#L163) comparing `CanonicalPromptHash(payload)` rather than the hash of the raw bytes.
- `PromptHash` is already computed over the canonical form, so its value would not change. It also does not pin the key order, which may matter for validation.
- This probably needs a devshard version gate, so that hosts switch together.

</div>

---

## 💬 Comments (3)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/rdp4by">@rdp4by</a></span>
    <span class="issues-meta-item">commented 2026-12-24 12:43 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Follow-up after a deeper check of main (214728f71).</p>
<p><strong>Confirmed with a Go test on the real functions.</strong> Client order <code>zeta, mike, alpha, kilo</code>: <code>normalizeChatRequestForModel</code> returns <code>alpha, kilo, mike, zeta</code>. <code>ModifyRequestBodyWithLogprobsMode</code> sorts on its own too, even without the gateway. <code>CanonicalPromptHash</code> is the same for the original and the sorted bytes.</p>
<p><strong>The "Possible fix" above misses several places:</strong>
- The validator rebuilds the request from a map once more: <code>common/validation/validation.go</code> L448, L510.
- Two more checks compare sha256 of the stored prompt with <code>PromptHash</code>: <code>devshard/cmd/devshardd/inference/recover.go</code> L44, L80.
- The gateway edits <code>tools[].function</code> in place (drops <code>strict</code>): <code>devshard/cmd/devshardctl/paramvalidators/tools.go</code> L94. This edit has to preserve key order.
- Builds of one version must agree on what hosts store and replay during a rolling update (<code>devshard/AGENTS.md</code>), so this looks like a change for a new devshard major version, not a gate inside the current one.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/vitaly-andr">@vitaly-andr</a></span>
    <span class="issues-meta-item">commented 2026-12-24 13:45 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@rdp4by, are you planning to submit a PR for this issue? I would also consider changing the prompt commitment itself, rather than retaining the order-insensitive canonical hash. This would require a coordinated protocol upgrade and changes to the CPU-based token verification introduced in #2199.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/rdp4by">@rdp4by</a></span>
    <span class="issues-meta-item">commented 2026-12-26 08:10 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@vitaly-andr The fix touches the gateway, the host and the validators, and it needs a coordinated upgrade, so it is better done by the core team. I agree that changing the prompt commitment itself is cleaner than keeping the order-insensitive hash.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2588](https://github.com/gonka-ai/gonka/issues/2588) every hour.
