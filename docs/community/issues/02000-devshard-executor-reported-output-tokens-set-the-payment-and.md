---
title: "#2000 — devshard: executor-reported output tokens set the payment and are checked only on sampled replays"
source: https://github.com/gonka-ai/gonka/issues/2000
issue_number: 2000
synced_at: 2026-12-25T14:53:22Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    devshard: executor-reported output tokens set the payment and are checked only on sampled replays
    <span class="issues-number">#2000</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-10-14 09:11 UTC</span>
    <span class="issues-meta-item">6 comments</span>
    <span class="issues-meta-item">Updated 2026-12-24 11:00 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
### Payment uses the executor's token counts

The executor signs `input_tokens` and `output_tokens` in its Finish, and the escrow pays for them, up to the amount reserved for the request. Nothing checks these counts unless a validator samples the inference for ML replay. The chain's default sampling rate is 10%, so most answers are never replayed.

Clients set a high output limit and usually get a short answer. Take a request of 350 bytes, as the gateway forwards it, with 90 input tokens and a 300-token answer. An honest executor is paid for 390 tokens. The gateway reserves one token per forwarded request byte plus `max_tokens`, so an executor that claims the whole reservation is paid for `350 + max_tokens`:

| `max_tokens` | Who allows it on OpenRouter (December 17, 2026) | Paid compared with honest |
| ---: | --- | ---: |
| 131,072 | Z.AI for GLM-5.3-Flash, where no provider allows less, and Groq for MiniMax-M2.7 | 337 times |
| 384,000 | DeepInfra, BaseTen and Cohere for DeepSeek-V4-Flash-0731 | 986 times |

Sampling alone still leaves a large overpayment. To avoid collecting `Invalid`s and being excluded, an executor could inflate only a few answers. Take 10 inflated answers out of 100 at the DeepSeek limit. About one of them is replayed; if the validators' votes confirm the fault, it loses its payment and brings one `Invalid`. The other nine are paid in full, and the total for the 100 answers is about 90 times the honest one.

The gateway's own cap is configurable and defaults to 4,096 tokens today, so the exposure grows with every step toward the limits clients expect.

### When the gateway opens a dispute

The executor ends an answer with a signed Finish message: the token counts it wants to be paid for and the hash of the answer. The gateway compares that message with what it actually received and can dispute it when the two do not fit: after the executor has confirmed it received the request, in a session at v7 or later, and before an ML vote is applied. A dispute only starts a check, and the charge stands while it runs.

| What happened | Reason |
| --- | --- |
| The executor signed a Finish, but the first choice of the answer the gateway received is empty and the answer reports no executor error | `EMPTY_STREAM` |
| What the gateway received matches neither of the two hashes in the Finish, for example because the answer broke off | `STREAM_UNBOUND` |
| The gateway could not measure the answer, for example because an event was cut or too large | `UNMEASURED` |
| The executor claims more output tokens than the text can hold, or more than `max_tokens` | `OUTPUT_ABOVE_BYTES` |
| The executor claims more input tokens than the request can hold. Requests with images are not compared. | `INPUT_ABOVE_BYTES` |

The gateway does not split text into tokens, so it compares the claim with bytes. It adds the few tokens a client never sees, such as the stop token, and doubles the sum. For 1,000 bytes of plain text and a model with 8 such tokens, an output claim above 2,016 opens a dispute. Tool calls add their markup to the sum, and for a model without an allowance only `max_tokens` is checked.

### What can cost the executor its payment

Other hosts of the same escrow settle the dispute. I call them CPU verifiers, because they use only the CPU of their ML node and generate nothing. A verifier asks the executor for the stored request and answer, makes sure they are the ones it signed, splits the text into tokens with the model's own chat template and tokenizer, and compares the result with the claim.

A verifier votes violation when:

- the executor refuses to hand over the stored answer until the time runs out, or says it is gone while it must still keep it;
- the stored answer is not the one the executor signed, or cannot be read;
- the stored answer has no tokens in its first choice;
- the claim is above what the stored text allows, more than three tokens above the number of tokens the ML node recorded for the first choice, or above `max_tokens`;
- the arguments of a tool call before the last one are not complete JSON. A model writes calls one after another, so every earlier call should be complete.

A host can switch off the first two. They are on by default.

A violation from the first verifier opens a vote of the escrow's hosts and counts as one of its votes. The charge goes back to the escrow, and the executor gets one `Invalid`, only if the violation votes, weighted by slots, exceed `VoteThreshold`, as with timeout votes.

The executor is not penalized when:

- the network broke the stream, and the stored answer is whole and passes the checks;
- its ML node failed, the stored answer shows that error, and the Finish claims no tokens, so it is paid nothing for that answer anyway;
- the gateway marks the request as interrupted by Proof of Compute, or the answer is empty, claims no output tokens, and the gateway cannot rule out that the executor was busy with Proof of Compute. The gateway then does not open a dispute;
- the answer has tool calls, and only the verifier's limit from its own count of the text is below the claim. When an answer is cut inside a call, the ML node may count tokens of the unfinished argument that it never sends, and the text does not always show the cut. So an honest count can be higher than the text shows;
- no verifier could count, for example because their ML nodes were busy, and no other check found a violation.

### How the dispute is settled

The gateway asks one verifier first. If it cannot finish the check, the gateway asks the next one, up to four if the escrow has that many. When a verifier finds a violation, or none of them could finish, the gateway asks the other hosts of the escrow to check the answer and vote. It stops when the votes are enough, nobody is left or its retries run out. If no host answers, the dispute stays open and the charge stands. Votes are weighted by slots.

```mermaid
flowchart TD
    A["Gateway disputes a Finish"] --> B["One verifier checks the answer"]
    B -->|The answer passes, or the CPU cannot settle it| C["The executor keeps the payment"]
    B -->|This verifier is busy or does not answer| D["Ask the next verifier"]
    D -->|Up to four in total| B
    D -->|Nobody left to ask| E["Other hosts of the escrow vote"]
    B -->|Violation found| E
    E -->|Violation votes above VoteThreshold| F["Refund the escrow, one Invalid for the executor"]
    E -->|Violation votes at or below VoteThreshold| C
```

If an ML replay vote is applied while the dispute is open, it closes the dispute and the usual ML rules apply. A CPU check earns no ML validation credit.

### What still needs ML replay

The verifier compares the claim with the stored text. It does not run the model, so some things stay out of its reach:

- **Moderate inflation.** The gateway does not split the answer into tokens. For streamed output it disputes a claim only when it is above `max_tokens` or above twice the sum of the answer's bytes and the model's allowances. At four to five bytes per token, the bytes alone allow eight to ten times the honest count. In a dispute the limit is about twice the verifier's own count, because the same text can be split into tokens in different ways. A smaller claim can still fail the checks on recorded tokens, on the input or on an earlier tool call; otherwise it passes.
- **An invented answer.** The executor can store and sign text that the model never wrote, with counts that fit it.
- **A cut stream with a longer stored answer.** The client got half of the answer, and the executor stored all of it. The verifier sees only the stored one. Replay can check the stored answer against the model, but not who cut the stream.
- **The output count of an answer with tool calls**, when the claim is above the verifier's limit. The last call may have been cut, usually by `max_tokens`. Depending on the tool parser, vLLM may count an unfinished argument without sending it. The verifier can close some cut strings and count them, but it cannot restore text it never got, and the text does not always show that something is missing.
- **An output format the signed request enforces:** JSON mode, a JSON schema, a regex, a list of choices or a call to a named tool. vLLM then allows only tokens that fit the format, and the model may write the same text in much smaller pieces. In a test that forced one-byte pieces of JSON, the count was three times the verifier's. So the verifier skips the output count of the text for these formats.
- **Prompts with images.** The size of an image does not tell how many tokens it costs, so the input count is not checked.
- **A verifier that works with the executor.** If it is the assigned verifier and answers before the group vote opens, its signed "valid" closes the dispute.

In the cases where the output count is skipped, the verifier still compares the claim with the number of tokens the ML node recorded and with `max_tokens`.

Ordinary ML sampling stays unchanged. A possible follow-up is to sample disputed inferences for ML replay more often.

In these cases the CPU checks leave the charge in place, and a replay could tell whether it should stand:

| What happened in the dispute | What a replay would check |
| --- | --- |
| The answer has tool calls, and the claim is above the verifier's count or a cut call could not be counted | Whether the output claim matches the replay's count, within three tokens |
| The client enforced the output format, and the verifier skipped the output count | Whether the output claim matches the replay's count, within three tokens |
| The claim is higher than the verifier's count, but less than twice as high | Whether the output claim matches the replay's count, within three tokens |
| The prompt has images, and the verifier skipped the input count | Whether the input claim matches the replay's count, within a small tolerance |
| The network has no token allowance for this model, so there was nothing to compare the text with | Both counts |
| No verifier could count: their ML nodes were busy, do not support the check, or did not answer | Both counts |
| The client got an empty, cut or different answer, but the stored one passed | Whether the stored answer agrees with the model |
| Some hosts voted for a violation, but not enough to exceed `VoteThreshold` | The same Finish, independently of the CPU votes |

Replay does not help when the executor has already deleted the answer after its storage period. When its ML node failed and it claimed no tokens, there is no payment to recover, though ML validation can still find the answer invalid.

Every host must pick the same inferences for replay, so besides a shared seed and the sampling rate the choice can use only what the shared inference record holds. It already holds the fact of the dispute, the gateway's reason and why individual verifiers passed their turn; other reasons are only in the signed votes. It does not show that a verifier skipped a count or met a cut tool call. Sampling those cases separately needs one more field.

### PRs

- #2088 lets the gateway dispute a Finish and the escrow's hosts settle it on the CPU. It covers empty, cut and mismatched answers.
- #2199 adds the token counts: the gateway compares them with the bytes, and the verifiers count the tokens.
- #2470 adds `usage_allowance` to the model record on chain: how many tokens an honest answer of that model may count beyond its visible text. Until then, #2199 uses built-in numbers for three models: DeepSeek-V4-Flash, MiniMax-M2.7 and GLM-5.3-Flash. #2199 already reads the chain field first, so once the chain has it, a proposal that launches a new model can set the numbers without a devshard release. #2199 has the script that measures them for a new model. It is a separate PR because the chain ships from its own branch, with the network upgrade.

### Related issues and PRs

- #1652 (a-kuprin) handles proved streaming errors as misses.
- #1823 (tcharchian) reports empty streams under PoC challenge load.
- #2003 (a-kuprin) lets execution continue after a streaming connection drops.

</div>

---

## 💬 Comments (6)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/cyberdelamain">@cyberdelamain</a></span>
    <span class="issues-meta-item">commented 2026-10-20 04:25 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@vitaly-andr On PR 2's rendered-output check: a gateway client can make the voters return <code>USAGE_INFLATED</code> against an honest executor. #2043's latest revision now hands this case to #2000 ("The case this does not settle"), so it lands here.</p>
<p>The gateway passes <code>logit_bias</code> up to ±100 (<code>cmd/devshardctl/request_filters_parameters.go:453</code> on <code>devshard-0.2.x-v6</code> @ <code>3c924cbf6</code>). Put +100 on a single-byte fragment token, e.g. id 159 on DeepSeek-V4-Flash-0731 (byte 0xE0) or id 224 on MiniMax-M2.7 (GLM-5.3-Flash behaves the same), and every generated token is that fragment. The decoded text always ends in U+FFFD, so the detokenizer emits nothing (<code>vllm/v1/engine/detokenizer.py:211-247</code> in gonka-ai/vllm <code>befecf605</code>), and the final chunk doesn't flush it either. The honest answer is an empty text with <code>finish_reason: "length"</code> and <code>completion_tokens = max_tokens</code>. I checked the detokenizer with <code>tokenizers</code> 0.23.3 <code>DecodeStream</code> on the published <code>tokenizer.json</code>: 256 forced steps give 0 characters, the control gives 64.</p>
<p>On that answer the voters see:</p>
<ul>
<li>positions: 256 against 256, no fault (<code>serving.py:731-738</code> still sends a chunk with logprobs when <code>return_token_ids</code> is set);</li>
<li>rendered output: an empty served turn, about 0 against 256, far above the 8-token tolerance, so step 4 votes <code>USAGE_INFLATED</code>, and the honest executor loses the payment and takes an <code>Invalid</code>.</li>
</ul>
<p>The byte-fragment row of the gap table is marked "covered by F = 2 at the gateway". That holds for the share of fragments in ordinary text. Here the client sets the share, up to every token, and nothing covers it on the voter side.</p>
<p>A blanket skip for positions that decode to nothing would open the case PR 2 is meant to catch: an inflating host could pad a short answer with fragment ids in empty-content chunks, and positions, decoded text and render would all agree. Two narrower exemptions keep that closed. The stored body keeps an id at every position (<code>compressLogprobsIn</code> drops only <code>bytes</code> and <code>logprob</code>, and the fork returns ids as <code>token</code>). So the voter can take out of the render comparison only:</p>
<ol>
<li>positions whose id carries a positive <code>logit_bias</code> in the request, which the voter already checks against <code>prompt_hash</code>, so a host can't add a bias the client didn't send;</li>
<li>an unfinished UTF-8 tail of at most 3 tokens, which the fixed tolerance already covers.</li>
</ol>
<p>Positions that produce no text should be judged by running the ids through the engine's incremental detokenizer, not <code>tokenizer.decode</code>: <code>decode([159] * 256)</code> returns 256 U+FFFD characters, while the stream emits nothing.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/vitaly-andr">@vitaly-andr</a></span>
    <span class="issues-meta-item">commented 2026-10-20 07:47 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@a-kuprin a question for PR 2: which vLLM build is the reference?</p>
<p>Hosts don't run one image. <code>hardware_nodes</code> for the epoch 430 members, nodes in <code>INFERENCE</code>:</p>
<table>
<thead>
<tr>
<th>MLNode</th>
<th>vLLM code</th>
<th>nodes</th>
</tr>
</thead>
<tbody>
<tr>
<td>3.1.0, 3.1.0-post3</td>
<td>gonka-ai/vllm <code>71ee49c4d</code> (<code>release/v0.28.0-glm53</code>) on a 0.28 dev base</td>
<td>123</td>
</tr>
<tr>
<td>3.0.16</td>
<td>fork <code>6e9684a17</code> on vLLM 0.25.1</td>
<td>11</td>
</tr>
<tr>
<td>4.0.0-sigma1, 3.1.0-post3-pfrun0</td>
<td><code>release/v0.30-decode-int</code> on vLLM 0.30.0</td>
<td>15</td>
</tr>
<tr>
<td>3.0.14, 0.2.0, 3.0.16-spark-pilot</td>
<td>no such image on ghcr</td>
<td>15</td>
</tr>
</tbody>
</table>
<p>I matched the vLLM files in each image's layers against the fork's commits by blob hash, and they are identical. <code>deploy/join</code> in main still defaults to 3.0.16. 3.1.0-post3 is documented only in #1734, and the chain pins neither the image nor the version.</p>
<p>The templates and parsers differ between these lines. DeepSeek-V4-Flash renders the same request without thinking by default on 0.25.1 and with thinking on 0.28. On 0.28, MiniMax-M2.7 with the chain's <code>--reasoning-parser minimax_m2_append_think</code> leaves the reasoning in <code>content</code>, which #1734 notes as well. The chain args take precedence over the node's, so operators can't change this. <code>docs/chat-api/deepseek-v4-flash-0731.md</code> on <code>decode-poc-int-0.2.16</code> already says that a mixed-build group disagrees on work nobody did wrong.</p>
<p>This corrects the issue text, which says MiniMax-M2.7 and DeepSeek-V4-Flash hosts run the fork at 0.25.1. Most of them run 3.1.0. The issue also says the renderer build is "pinned per model next to the engine build the hosts run", but nothing pins the engine build today, so there is nothing to pin the renderer next to.</p>
<p>Should the reference be the build most hosts run (3.1.0 today), or will the image be pinned per model on chain?</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/vitaly-andr">@vitaly-andr</a></span>
    <span class="issues-meta-item">commented 2026-10-20 07:51 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@cyberdelamain Thanks, confirmed. With <code>logit_bias</code> +100 on a single-byte fragment, the stream detokenizer emits nothing on all three models, so an honest empty answer would be voted <code>USAGE_INFLATED</code>. I'm preparing tests on fixtures built from the real tokenizers and parsers of the builds the hosts run. They will cover this case and others like it. Your review will be welcome when I open the PR.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/a-kuprin">@a-kuprin</a></span>
    <span class="issues-meta-item">commented 2026-10-24 07:28 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <blockquote>
<p>4. a question for PR 2: which vLLM build is the reference?</p>
</blockquote>
<p>Every should be supported. I don't think we should limit users which vllm they use.</p>
<p>What is practical differences between them for these changes?</p>
<p>We force reasoning anyway</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/vitaly-andr">@vitaly-andr</a></span>
    <span class="issues-meta-item">commented 2026-10-30 13:58 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Follow-up on the rendered-output check and <a href="https://github.com/gonka-ai/gonka/issues/2000#issuecomment-6283357319">the <code>logit_bias</code> case</a>: the voter sees the answer text, while the executor reports the token positions generated by the model. Request parameters can make those two counts diverge even for an honest executor.</p>
<ul>
<li><code>logit_bias</code> and <code>bad_words</code> can force a different token spelling; a byte-fragment token forced repeatedly can produce positions without visible text.</li>
<li>vLLM's <code>allowed_token_ids</code> can restrict sampling to the same kind of fragment. In a CPU experiment with synthetic logits, the sampler selected token 159; repeating it 256 times through vLLM's stream processor produced 256 positions, while the real CPU renderer counted zero output tokens. The PR 2 voter classified that result as inflated.</li>
<li><code>truncate_prompt_tokens</code> can affect both render requests used to count the assistant turn. With a limit of 1, both renders returned one token, so their difference was zero. On a test stream with 9 positions, the PR 2 voter classified the result as inflated.</li>
</ul>
<p>The normal gateway on the <code>devshard/v7</code> base already rejects the last two fields as unsupported. That does not protect the executor from a gateway that signs a request without applying those filters. For <code>logit_bias</code>, <code>bad_words</code>, and <code>allowed_token_ids</code>, the current local PR 2 changes reject the client control at the gateway and remove it when preparing execution, replay and the voter's request. For <code>truncate_prompt_tokens</code>, the handling on the executor and voter paths still needs a decision.</p>
<p>These are CPU reproductions with synthesized token sequences, not GPU generation or a full signed-network run. They show the render and voter behavior for the constructed outputs; they do not establish an observed false vote or payment loss in the live network.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/vitaly-andr">@vitaly-andr</a></span>
    <span class="issues-meta-item">commented 2026-12-24 11:00 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@akup @Ryanchen911 @qdanik Parts 1 (#2088) and 2 (#2199) are ready. #2583 adds load scenarios that check they do what they promise. In a 15-minute run where one of six ML nodes inflates its token counts or returns empty answers, all 1,640 spoiled answers were refunded and no honest answer was. With all nodes honest, nothing was refunded.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2000](https://github.com/gonka-ai/gonka/issues/2000) every hour.
