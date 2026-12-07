---
title: "#2234 — Maintenance window: Review & activation"
source: https://github.com/gonka-ai/gonka/issues/2234
issue_number: 2234
synced_at: 2026-12-07T08:33:19Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Maintenance window: Review & activation
    <span class="issues-number">#2234</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/tcharchian">@tcharchian</a> opened 2026-11-06 06:14 UTC</span>
    <span class="issues-meta-item">6 comments</span>
    <span class="issues-meta-item">Updated 2026-12-03 03:52 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #c2e0c6; color: #24292f; border-color: #c2e0c6;">Priority: Low</span></div>
</div>

<div class="issues-content" markdown="1">
*(empty)*
</div>

---

## 💬 Comments (6)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/cyberdelamain">@cyberdelamain</a></span>
    <span class="issues-meta-item">commented 2026-11-06 22:24 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <h1>1850 is relevant here. With current params the confirmation PoC trigger comes 281 blocks before evaluation, and the schedule lead is only 100 blocks, so a host that sees the trigger can still put a 1-block window on the evaluation block and be skipped by it. The PR rejects any window that covers an in-progress evaluation.</h1>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/maksimenkoff">@maksimenkoff</a></span>
    <span class="issues-meta-item">commented 2026-11-06 22:45 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>One thing to fix first, in ClaimRewards: a window touching an epoch at all (a single block at its end is enough) currently skips the missed-validation check for the entire epoch. Once claim_validation_enabled is on as well, default credit params let a host validate in just 1 epoch out of 21. My PR #2212 limits the waiver to inferences created inside the window.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/gafrustam">@gafrustam</a></span>
    <span class="issues-meta-item">commented 2026-11-16 11:40 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Reviewed the spec against <code>upgrade-v0.2.17</code> (aa3c763ab) and current mainnet params. Besides #1850 and #2212, three things look worth settling before <code>maintenance_enabled</code> is turned on, plus two notes.</p>
<p><strong>1. The confirmation PoC exemption never reaches a host that was down for generation.</strong>
<code>evaluateConfirmation</code> skips hosts that are in an ACTIVE window at the evaluation block. On mainnet generation is T+2…T+36 and evaluation is T+281, 245 blocks later, while <code>maintenance_max_window_blocks</code> is 200. A window that covers evaluation starts at T+82 or later, so its host was online for generation. A window that overlaps generation ends by T+235 and is evaluated as usual with little or nothing measured: confirmation weight drops to the preserved part, and below <code>alpha_threshold</code> the host goes INACTIVE and is slashed (#2208).</p>
<p>With 4 expected events over a 14,090-block trigger range, a trigger falls inside a 200-block window with probability 5.5%. That is about 1 in 18 full windows for an honest host.</p>
<p>Suggestion: decide the exemption by overlap with the event, i.e. the reservation was ACTIVE at some block of <code>[GenerationStart, ValidationEnd]</code>. With the scheduling check from #1850 such a reservation predates the trigger (apart from the same-block case noted there), and a window placed on the evaluation block alone no longer exempts. The index from #2212 gives the lookup.</p>
<p><strong>2. DKG is not protected.</strong> The spec forbids overlap with DKG. <code>checkEpochPhaseOverlap</code> rejects PoC, PoC validation and the single <code>SetNewValidators</code> block. DKG starts at <code>EndOfPoCValidation</code> (P+280) and runs 5+3+3 blocks. A window P+281…P+399 is accepted and covers dealing and verification. Suggestion: reject the whole <code>[EndOfPoCValidation, SetNewValidators]</code> range (120 blocks, 0.8% of the epoch).</p>
<p><strong>3. The 10% power cap excludes the largest hosts.</strong> <code>checkConcurrencyLimits</code> counts the applicant's own power. Validator sets at 30 heights one epoch apart (6,620,015…7,066,354):</p>
<table>
<thead>
<tr>
<th>share of consensus power</th>
<th>validators</th>
<th>their power together</th>
</tr>
</thead>
<tbody>
<tr>
<td>above 10%: can never schedule</td>
<td>1–6, median 2.5</td>
<td>15–77%, median 35%</td>
</tr>
<tr>
<td>5–10%: cannot overlap with each other</td>
<td>1–8, median 6</td>
<td>median 49%</td>
</tr>
</tbody>
</table>
<p>So about a third of the power has no maintenance path, and <code>max_concurrent_validators = 3</code> is reachable only by small hosts. Is that intended? If not, one option is to let a reservation that is alone in its interval pass up to a higher single-validator limit.</p>
<p><strong>Notes</strong>
- With <code>signed_blocks_window = 100</code> and <code>min_signed_per_window = 0.5</code>, an outage of up to 50 blocks never jails. A window starts to help above 50 blocks, which is 3 epochs of credit; a full 200-block window (18.7 min) takes 10 epochs. Worth stating in the host docs.
- Devshard does not know about maintenance: escrow slots are drawn for hosts in a window, and settlement misses are waived only for PoC challenges. <code>GetRandomExecutor</code> and the expiry waiver cover the classic path only. The cost today is small: 200 blocks is 1.3% of an epoch against the 10% reward test, and the median host miss rate in epoch 457 was 1.2%. Still, the gateway could skip hosts in an active window.</p>
<p>Params and validator sets are from public mainnet RPC; I can share the two scripts. Code was read, not run.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Ryanchen911">@Ryanchen911</a></span>
    <span class="issues-meta-item">commented 2026-11-17 05:45 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I implemented the original maintenance windows in #998. I'll take the DKG overlap fix first, then a separate follow-up for the confirmation PoC exemption, coordinating with #1850 and #2212.</p>
<p>The DKG PR will cover the full critical interval, boundary and cross-epoch cases, and agreement between the schedulability query and the transaction. The CPoC follow-up will cover maintenance overlapping the event but completed before evaluation, with protection against reactive scheduling and the same-trigger-block case.</p>
<p>I'll also add activation regressions for preserved weight/collateral during covered downtime and normal duties and penalties after the window ends.</p>
<p>Update: the DKG fix is in #2275 and the CPoC fix is in #2276. The activation regression also exposed a separate existing slashing-wiring omission: dependency injection copies the keeper into the module before the maintenance checker is attached, so ACTIVE maintenance still accumulates missed signatures. #2278 fixes that application wiring and carries the downtime/recovery regression; the registered-module test reproduces the failure before the fix and passes afterward.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Ryanchen911">@Ryanchen911</a></span>
    <span class="issues-meta-item">commented 2026-12-03 03:30 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <h3>Proposal: keep maintenance bookings unchanged and make the confirmation PoC draw independent of the proposer</h3>
<h1>2276 protects a host whose booked maintenance actually overlaps confirmation PoC generation, even if the window has ended by evaluation. One activation blocker remains: the draw uses the current block hash, so its proposer can influence whether a check falls inside an existing booking. The per-proposer cap in #2058 would still leave that choice within the quota. <a href="https://github.com/gonka-ai/gonka/pull/2276#issuecomment-7111563939">Review discussion</a></h1>
<p>I propose changing the draw in a separate consensus PR. Hosts would keep the same booking hours, lead time, cancellation deadline and credit cost. A valid one-block overlap would still qualify. The new draw should meet three conditions:</p>
<ol>
<li><strong>Lock eligibility before the result is knowable.</strong> For each eligible height, fix the draw round, its parameters and the generation interval in advance. By the time anyone can know the result, no booking or cancellation can change who qualifies for that round.</li>
<li><strong>Give every validator the same decision.</strong> Bind the proof to the prescribed round and derive the draw for this chain, epoch and height. Transaction ordering, signer selection and delivery order must not change the outcome or move the check.</li>
<li><strong>Define what happens when a proof is late or missing.</strong> A sender must not be able to turn a missed delivery into a skipped check or a fresh draw. The recovery rule must preserve chain liveness and must not impose a duty after the host’s generation window has passed.</li>
</ol>
<p>I suggest a testnet trial with no effect on rewards or penalties. If an external source is acceptable, I would evaluate a verifiable beacon such as drand first. The decisive test is to pause Gonka while the beacon keeps publishing, then resume and check that nobody can change eligibility with the result already known. A Gonka-operated alternative would use dedicated CPoC keys, isolated from bridge signing, and would need to demonstrate timely proofs through validator rotation and signer outages. Both candidates should pass delayed-delivery, restart and cancellation/rebooking tests. <a href="https://docs.drand.love/docs/specification/">drand protocol</a></p>
<p>My recommendation is to keep <code>maintenance_enabled=false</code> on mainnet until a candidate passes those tests and the failure rule has had independent review. Is an external beacon an acceptable dependency for the trial, or should we evaluate only a Gonka-validator-operated source?</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Ryanchen911">@Ryanchen911</a></span>
    <span class="issues-meta-item">commented 2026-12-03 03:52 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <h3>Alternative for #2234: one maintenance exemption between measured confirmations</h3>
<p>There is a narrower alternative to <a href="https://github.com/gonka-ai/gonka/issues/2234#issuecomment-7366643153">changing the CPoC draw</a>. We can keep the draw and honor approved downtime, including a single block of overlap with generation. The proposed guarantee is per participant: after maintenance excuses one enforced confirmation, the participant must pass a later, independent measurement before booking another protected window. This limits consecutive maintenance exemptions. Proposer influence over the draw itself remains a separate issue.</p>
<p><strong>1. Booking a second window in advance.</strong> Reserve the participant’s exemption in the same transaction that accepts the first booking. Keep it associated with that reservation across activation, completion and epoch changes. The existing reservation fields cannot serve as this lock. In a local test against #2276, activation cleared the scheduled ID at height 2036, completion cleared the active ID at 2037, and the reservation still qualified for protection at evaluation at 2281. <a href="https://github.com/gonka-ai/gonka/blob/1e7fa3e1f34368dca4ec3f891fe10cdc6126bfe1/inference-chain/x/inference/keeper/maintenance_lifecycle.go#L197-L209">Reservation lifecycle</a> · <a href="https://github.com/gonka-ai/gonka/blob/1e7fa3e1f34368dca4ec3f891fe10cdc6126bfe1/inference-chain/x/inference/keeper/maintenance_confirmation.go#L86-L114">Evaluation of completed windows</a></p>
<ul>
<li>While the first booking is outstanding, both the availability query and the booking transaction should say that a second protected window is unavailable, even if its dates are much later.</li>
<li>Release the hold after a valid cancellation. For an honored window, release it once the window has ended and every relevant round has settled without using the exemption. If maintenance excused a duty, restore eligibility only after a later enforced round outside that window records a qualifying measurement for that participant. Honest hosts may therefore have to wait to book again.</li>
<li>Record settlement once per participant and round. Tracking-only rounds, preserved weight alone, skipped evaluations and replayed results cannot establish a fresh pass. An evaluation error needs a retry or explicit resolution. The current evaluator can skip work or log an error while the round completes, so the maintenance logic needs an explicit outcome from evaluation. The draw can stay unchanged. <a href="https://github.com/gonka-ai/gonka/blob/1e7fa3e1f34368dca4ec3f891fe10cdc6126bfe1/inference-chain/x/inference/module/confirmation_poc.go#L329-L343">Evaluation paths</a> · <a href="https://github.com/gonka-ai/gonka/blob/1e7fa3e1f34368dca4ec3f891fe10cdc6126bfe1/inference-chain/x/inference/module/confirmation_poc.go#L431-L503">Measured and preserved weight</a></li>
</ul>
<p><strong>2. One approved window covering multiple rounds.</strong> With the mainnet timing parameters checked for this review, a trigger at height 2000 has its last generation block at 2036. The active event clears at 2401, and the earliest next generation starts at 2403. A window touching both needs at least <strong>368 blocks</strong>, counting both endpoints. The current maximum is <strong>200 blocks</strong>. I verified that boundary using the event transitions in #2276 and independently enumerated 254,200 combinations of window start and duration. No window of 367 blocks or fewer touched both generation periods. <a href="https://github.com/gonka-ai/gonka/blob/1e7fa3e1f34368dca4ec3f891fe10cdc6126bfe1/inference-chain/x/inference/types/confirmation_poc_event.go#L3-L26">Timing helpers</a> · <a href="https://github.com/gonka-ai/gonka/blob/1e7fa3e1f34368dca4ec3f891fe10cdc6126bfe1/inference-chain/x/inference/module/confirmation_poc.go#L66-L105">Active-event guard</a> · <a href="https://github.com/gonka-ai/gonka/blob/1e7fa3e1f34368dca4ec3f891fe10cdc6126bfe1/inference-chain/x/inference/module/confirmation_poc.go#L357-L370">Event clearance</a></p>
<p>The 368-block bound depends on those parameters. To promise one exempt round per measured pass, booking must enforce the safe duration, and any timing, duration-limit or upgrade change must preserve the guarantee for already accepted windows and in-flight rounds. One simple rollout rule is to defer an incompatible change until the affected bookings and rounds have settled. Checking only at booking time is insufficient. A longer window that can cover two rounds cannot both promise protection throughout and enforce a one-round allowance.</p>
<p><strong>Validation scope.</strong> Five existing #2276 module tests and two additional local checks passed against commit <code>1e7fa3e1</code>. A separate five-test model exercised all six orderings of window completion, round settlement and a second booking request, plus cancellation, repeat settlement and parameter changes after approval. The exemption accounting and parameter-change guard are proposed follow-up work.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2234](https://github.com/gonka-ai/gonka/issues/2234) every hour.
