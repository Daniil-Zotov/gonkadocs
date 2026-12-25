---
title: "#2422 — Confirmation PoC can remove every member of the epoch group, and the next epoch formation halts the chain"
source: https://github.com/gonka-ai/gonka/issues/2422
issue_number: 2422
synced_at: 2026-12-25T20:39:20Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Confirmation PoC can remove every member of the epoch group, and the next epoch formation halts the chain
    <span class="issues-number">#2422</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a> opened 2026-12-09 17:12 UTC</span>
    <span class="issues-meta-item">4 comments</span>
    <span class="issues-meta-item">Updated 2026-12-23 06:01 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span></div>
</div>

<div class="issues-content" markdown="1">
## Summary

On `upgrade-v0.2.17` (checked at `84a13ec5c`), a confirmation PoC event removes every member that fails it from the epoch group, and nothing stops it at the last one. **If every member of the root epoch group is removed within one epoch, the next epoch formation returns `no eligible participants for upcoming epoch N` from EndBlock and the chain halts.** The same code is in the mainnet `v0.2.16-post5` source (`9c415b0ab`), `upgrade-v0.2.18` and `upgrade-v0.2.18-sdk`.

## How it is supposed to work

When nobody gets a validation majority in a regular PoC, the fallback (#1457) keeps the current validators for the next epoch. Only an empty carry is meant to halt (#2256, `TestOnEndOfPoCValidationStage_EmptyFallbackHalts`).

## What happens in a confirmation PoC

- A member passes an event only if validators holding more than 50% of total network weight vote its nonces valid (guardians break a tie only when all of them agree), or if its preserved nodes alone give a ratio of at least `alpha_threshold`. Otherwise it becomes INACTIVE and is removed from the epoch groups.
- So a fault on the validator side alone removes every member that is not preserved. The members submit nonces, nobody votes, and everyone is removed.
- Removals add up over the events of an epoch: a member saved by its preserved node in one event is removed in the next.
- With the real `x/group`, removing the last member returns `group must not be empty` after the row is already deleted, and EndBlock ignores the error. The group has no member rows either way.
- The next PoC validation snapshot takes its voters from the live group. With no members it has no voting power, every commit is rejected, and the fallback has nobody to carry.

## Where

All links are at `84a13ec5c`.

- Pass rule: [`confirmation_poc.go` L685](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/confirmation_poc.go#L685), vote majority [`chainvalidation.go` L337-L345](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/chainvalidation.go#L337-L345), guardian tiebreak [L393-L403](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/chainvalidation.go#L393-L403).
- No case for every member failing: [`foldEventReadings` L542-L573](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/confirmation_poc.go#L542-L573). A ratio below `alpha_threshold` gives INACTIVE ([`status.go` L141-L150](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/calculations/status.go#L141-L150)) and the removal ([`participant_status.go` L137-L139](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/keeper/participant_status.go#L137-L139)).
- Next snapshot: voters from the live group ([`module.go` L1206-L1213](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/module.go#L1206-L1213)), no voting power at weight 0 ([L1312-L1314](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/module.go#L1312-L1314)), commits rejected ([`chainvalidation.go` L283-L288](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/chainvalidation.go#L283-L288)).
- Halt: the fallback carries only members still in the group and not excluded this epoch ([`epoch_fallback.go` L234-L241](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/epoch_fallback.go#L234-L241)), formation aborts when the carry is empty ([L133-L145](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/epoch_fallback.go#L133-L145)), EndBlock returns the error ([`module.go` L494-L498](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/module.go#L494-L498)).

## Observed in a unit test

The test below runs the real `updateConfirmationWeights`, `captureValidationSnapshot` and `onEndOfPoCValidationStage` in sequence. Epoch 1 has a veteran (weight 100, all model-a voting power) and a delegator (weight 49). In the next PoC a newcomer commits weight 100 and both members vote it valid. Results are the same on `84a13ec5c` and on the `v0.2.16-post5` source.

| Variant | Confirmation PoC event | Result |
|---|---|---|
| `none-fail` | both submit nonces, the veteran votes | epoch 2 forms, newcomer seated |
| `all-fail` | nobody submits nonces | both removed, `no eligible participants for upcoming epoch 2` |
| `all-fail-preserved` | as `all-fail`, the veteran's node is in the preserved snapshot at formation | same error |
| `validators-silent` | both submit nonces, nobody votes | same error |
| `two-events` | event 1: the veteran is preserved, the delegator fails; event 2: the veteran fails | same error |

```
[validators-silent] after event 1: veteran status=INACTIVE ratio=0 excluded=true
[validators-silent] after event 1: delegator status=INACTIVE ratio=0 excluded=true
[validators-silent] next PoC snapshot: total_network_weight=0 model_voting_powers=
[validators-silent] onEndOfPoCValidationStage err=no eligible participants for upcoming epoch 2 seated=[] fallback=false reason=""
```

## Mainnet impact today

None so far.

- The root group has 16 members in epoch 483. In every epoch 384–483 at least 12 members were left after exclusions (12 of 21 in epoch 482).
- The largest single event in epochs 481–482 removed 7 of 21 hosts (epoch 482, height 7434610). Every exclusion in those two epochs has reason `failed_confirmation_poc`.
- Validators already go silent on mainnet: #2323.
- If it happens, the chain halts at the end of the next PoC validation stage, so within one epoch (about 23 h). In #2256 the same binary failed the same height again after a restart.

## Why the tests don't catch it

No test runs a confirmation PoC event that removes every member and then forms the next epoch. `TestOnEndOfPoCValidationStage_EmptyFallbackHalts` covers only the end state.

## Question / proposal

Should a confirmation PoC event that would empty the root group, or in which no member gets a validation majority, be voided, the way the PoC fallback keeps the current validators? Keeping the last member's row in `RemoveMember` also avoids the halt in this test, but then an excluded member is the only voter of the next PoC.

Related: #1457, #2256, #2323.

## Steps to reproduce

1. Save the test below as `inference-chain/x/inference/module/qa_cpoc_then_formation_test.go`.
2. `cd inference-chain && go test ./x/inference/module/ -run TestQA_CPoCAllFailThenNextEpochFormation -v`
3. Expected: epoch 2 forms in all five variants. Actual: only `none-fail` forms it, the other four fail with `no eligible participants for upcoming epoch 2`.

<details><summary>Test code</summary>

```go
package inference

import (
	"context"
	"fmt"
	"testing"

	"cosmossdk.io/collections"
	sdk "github.com/cosmos/cosmos-sdk/types"
	"github.com/stretchr/testify/require"

	"github.com/productscience/inference/x/inference/types"
)

// One confirmation PoC event in which every member of the current epoch group
// fails, then the next PoC: validation snapshot and epoch formation.
// Real code: updateConfirmationWeights (called on VALIDATION->COMPLETED,
// confirmation_poc.go L337), captureValidationSnapshot,
// onEndOfPoCValidationStage. The group keeper is the package's stubGroupKeeper,
// which deletes the row on a weight-0 update and never errors; the real x/group
// also deletes the row of the last member and then returns "group must not be
// empty", so the last member's status stays ACTIVE there (it is INACTIVE here).
// Either way the group has no rows after the event.
//
// Current epoch 1: veteran (weight 100, the only model-a voting power) and
// delegator (49), each with an own model-a node. Next PoC: a newcomer commits
// weight 100 and both current members validate it.
//
// Variants: none-fail (control); all-fail (no member submits nonces);
// all-fail-preserved (same, the veteran's node is in the preserved snapshot read
// at formation); validators-silent (both submit nonces, nobody votes);
// two-events (event 1: the veteran is preserved and only the delegator fails;
// event 2: the veteran fails).
func TestQA_CPoCAllFailThenNextEpochFormation(t *testing.T) {
	for _, variant := range []string{"none-fail", "all-fail", "all-fail-preserved", "validators-silent", "two-events"} {
		t.Run(variant, func(t *testing.T) {
			f := newFormationRecoveryFixture(t, noopCollateralKeeper{}, 0, 2)
			k := f.keeper
			const trigger = int64(150)
			ctx := f.ctx.WithBlockHeight(trigger)
			epoch := f.currentEpoch.Index

			params, err := k.GetParams(ctx)
			require.NoError(t, err)
			params.ConfirmationPocParams.AlphaThreshold = types.DecimalFromFloat(0.5)
			require.NoError(t, k.SetParams(ctx, params))
			// The fixture has no bank keeper. With active participants set for epoch 1,
			// SettleAccounts runs at formation; it only logs its errors.
			f.module.keeper.BankKeeper = qaE2ENoopBank{}
			require.NoError(t, k.PrecomputeSPRTValues(ctx))

			nodes := map[string]string{f.veteran: "veteran-node", f.delegator: f.delegator + "-node"}
			weights := map[string]int64{f.veteran: 100, f.delegator: 49}
			require.NoError(t, k.SetActiveParticipants(ctx, types.ActiveParticipants{
				EpochId: epoch, CapWeightApplied: true,
				Participants: []*types.ActiveParticipant{
					{Index: f.veteran, Weight: 100, CapWeight: 100, Models: []string{f.modelID},
						VotingPowers: []*types.ModelVotingPower{{ModelId: f.modelID, VotingPower: 100}},
						MlNodes:      []*types.ModelMLNodes{{MlNodes: []*types.MLNodeInfo{{NodeId: nodes[f.veteran], PocWeight: 100}}}}},
					{Index: f.delegator, Weight: 49, CapWeight: 49, Models: []string{f.modelID},
						MlNodes: []*types.ModelMLNodes{{MlNodes: []*types.MLNodeInfo{{NodeId: nodes[f.delegator], PocWeight: 49}}}}},
				},
			}))

			// Confirmation weight scale for model-a, coefficient 1 (set here: not every
			// version's fixture fills it), and confirmation weight = weight.
			root, _ := k.GetEpochGroupData(ctx, epoch, "")
			root.ConfirmationWeightScales = []*types.ConfirmationWeightScale{{ModelId: f.modelID,
				EffectiveCoefficient: types.DecimalFromFloat(1), WeightScaleFactor: types.DecimalFromFloat(1)}}
			for _, vw := range root.ValidationWeights {
				vw.ConfirmationWeight = vw.Weight
			}
			k.SetEpochGroupData(ctx, root)

			// One confirmation PoC event. commit: both members submit nonces. validate: the
			// veteran (all model-a voting power) votes them valid. preserved: this member's
			// node is preserved for this event (snapshot anchor = trigger height).
			event := func(trig int64, seq uint64, commit, validate bool, preserved string) {
				ectx := ctx.WithBlockHeight(trig)
				if preserved != "" {
					require.NoError(t, k.SetPreservedNodesSnapshot(ectx, types.PreservedNodesSnapshot{
						EpisodeAnchorHeight: trig,
						ModelPreservedNodes: []*types.ModelPreservedNodes{{ModelId: f.modelID,
							Participants: []*types.ParticipantPreservedNodes{{ParticipantId: preserved, NodeIds: []string{nodes[preserved]}}}}},
					}))
				}
				f.module.captureConfirmationValidationSnapshot(ectx, trig, trig)
				csnap, cfound, err := k.GetPoCValidationSnapshot(ectx, trig)
				require.NoError(t, err)
				t.Logf("[%s] event %d at %d: commit=%v validate=%v preserved=%q snapshot found=%v model_voting_powers=%s",
					variant, seq, trig, commit, validate, preserved, cfound, qaE2EVP(csnap))
				for _, p := range []string{f.veteran, f.delegator} {
					if commit {
						require.NoError(t, k.SetPoCV2StoreCommit(ectx, types.PoCV2StoreCommit{
							ParticipantAddress: p, PocStageStartBlockHeight: trig, Count: uint32(weights[p]),
							RootHash: make([]byte, 32), CommitBlockHeight: trig, ModelId: f.modelID,
						}))
						require.NoError(t, k.SetMLNodeWeightDistribution(ectx, types.MLNodeWeightDistribution{
							ParticipantAddress: p, PocStageStartBlockHeight: trig, ModelId: f.modelID,
							Weights: []*types.MLNodeWeight{{NodeId: nodes[p], Weight: uint32(weights[p])}},
						}))
					}
					if validate {
						require.NoError(t, k.SetPocValidationV2(ectx, types.PoCValidationV2{
							ParticipantAddress: p, ValidatorParticipantAddress: f.veteran,
							PocStageStartBlockHeight: trig, ValidatedWeight: weights[p], ModelId: f.modelID,
						}))
					}
				}
				require.NoError(t, f.module.updateConfirmationWeights(ectx, &types.ConfirmationPoCEvent{
					EpochIndex: epoch, EventSequence: seq, TriggerHeight: trig,
					Phase: types.ConfirmationPoCPhase_CONFIRMATION_POC_COMPLETED,
				}))
				for _, p := range []string{f.veteran, f.delegator} {
					pt, _ := k.GetParticipant(ectx, p)
					excluded, err := k.ExcludedParticipantsMap.Has(ectx, collections.Join(epoch, sdk.MustAccAddressFromBech32(p)))
					require.NoError(t, err)
					ratio := "nil"
					if r := pt.CurrentEpochStats.ConfirmationPoCRatio; r != nil {
						ratio = r.ToDecimal().String()
					}
					t.Logf("[%s] after event %d: %s status=%s ratio=%s excluded=%v", variant, seq, qaE2EName(f, p), pt.Status, ratio, excluded)
				}
				for _, gid := range []uint64{77, 78} {
					t.Logf("[%s] after event %d: group %d rows=%d", variant, seq, gid, len(f.groupStub.findMembersForGroup(ectx, gid)))
				}
			}
			switch variant {
			case "none-fail":
				event(trigger, 1, true, true, "")
			case "all-fail", "all-fail-preserved":
				event(trigger, 1, false, false, "") // no member submits nonces
			case "validators-silent":
				event(trigger, 1, true, false, "") // nonces submitted, no validation votes
			case "two-events":
				event(trigger, 1, false, false, f.veteran) // veteran preserved: only the delegator fails
				event(trigger+10, 2, false, false, "")     // the veteran fails
			}

			// Preserved node of the veteran in the snapshot read at formation.
			if variant == "all-fail-preserved" {
				require.NoError(t, k.SetPreservedNodesSnapshot(ctx, types.PreservedNodesSnapshot{
					EpisodeAnchorHeight: f.upcomingEpoch.PocStartBlockHeight,
					ModelPreservedNodes: []*types.ModelPreservedNodes{{ModelId: f.modelID,
						Participants: []*types.ParticipantPreservedNodes{{ParticipantId: f.veteran, NodeIds: []string{nodes[f.veteran]}}}}},
				}))
			}

			// Next PoC at height 200: newcomer commits 100, both current members validate it.
			pocStart := f.upcomingEpoch.PocStartBlockHeight
			f.module.captureValidationSnapshot(ctx.WithBlockHeight(pocStart), pocStart, pocStart, "qa")
			snap, found, err := k.GetPoCValidationSnapshot(ctx, pocStart)
			require.NoError(t, err)
			require.True(t, found)
			t.Logf("[%s] next PoC snapshot: total_network_weight=%d model_voting_powers=%s", variant, snap.TotalNetworkWeight, qaE2EVP(snap))
			require.NoError(t, k.SetPoCV2StoreCommit(ctx, types.PoCV2StoreCommit{
				ParticipantAddress: f.newcomer, PocStageStartBlockHeight: pocStart, Count: 100, ModelId: f.modelID,
			}))
			require.NoError(t, k.SetMLNodeWeightDistribution(ctx, types.MLNodeWeightDistribution{
				ParticipantAddress: f.newcomer, PocStageStartBlockHeight: pocStart, ModelId: f.modelID,
				Weights: []*types.MLNodeWeight{{NodeId: f.newcomer + "-node", Weight: 100}},
			}))
			for _, v := range []string{f.veteran, f.delegator} {
				require.NoError(t, k.SetPocValidationV2(ctx, types.PoCValidationV2{
					ParticipantAddress: f.newcomer, ValidatorParticipantAddress: v,
					PocStageStartBlockHeight: pocStart, ValidatedWeight: 100, ModelId: f.modelID,
				}))
			}

			preserved := []string{}
			for _, p := range f.module.PreservedParticipantsFromCurrentEpoch(ctx, f.upcomingEpoch) {
				preserved = append(preserved, fmt.Sprintf("%s:%d", qaE2EName(f, p.Index), p.Weight))
			}
			t.Logf("[%s] preserved carry into epoch 2: %v", variant, preserved)

			err = f.module.onEndOfPoCValidationStage(ctx.WithBlockHeight(250), 250, 1_000)
			ap, _ := k.GetActiveParticipants(ctx, f.upcomingEpoch.Index)
			seated := []string{}
			for _, p := range ap.Participants {
				seated = append(seated, fmt.Sprintf("%s:%d", qaE2EName(f, p.Index), p.Weight))
			}
			reason, fallback := fallbackEventReason(ctx)
			t.Logf("[%s] onEndOfPoCValidationStage err=%v seated=%v fallback=%v reason=%q", variant, err, seated, fallback, reason)
			// EndBlock returns this error (module.go L496-L498): the block fails and the chain halts.
			require.NoError(t, err, "epoch formation after the confirmation PoC event")
		})
	}
}

func qaE2EName(f formationRecoveryFixture, addr string) string {
	switch addr {
	case f.veteran:
		return "veteran"
	case f.delegator:
		return "delegator"
	case f.newcomer:
		return "newcomer"
	}
	return addr
}

func qaE2EVP(s types.PoCValidationSnapshot) string {
	out := ""
	for _, m := range s.ModelVotingPowers {
		out += m.ModelId + "["
		for _, v := range m.VotingPowers {
			out += fmt.Sprintf("%s:%d ", v.Address[:12], v.VotingPower)
		}
		out += "] "
	}
	return out
}

// qaE2ENoopBank accepts every bank call (the fixture has no bank keeper).
type qaE2ENoopBank struct{}

func (qaE2ENoopBank) SendCoinsFromModuleToAccount(context.Context, string, sdk.AccAddress, sdk.Coins, string) error {
	return nil
}
func (qaE2ENoopBank) SendCoinsFromModuleToModule(context.Context, string, string, sdk.Coins, string) error {
	return nil
}
func (qaE2ENoopBank) SendCoinsFromAccountToModule(context.Context, sdk.AccAddress, string, sdk.Coins, string) error {
	return nil
}
func (qaE2ENoopBank) MintCoins(context.Context, string, sdk.Coins, string) error { return nil }
func (qaE2ENoopBank) BurnCoins(context.Context, string, sdk.Coins, string) error { return nil }
func (qaE2ENoopBank) LogSubAccountTransaction(context.Context, string, string, string, sdk.Coin, string) {
}
```

</details>

</div>

---

## 💬 Comments (4)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a></span>
    <span class="issues-meta-item">commented 2026-12-09 17:12 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian fyi</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/gafrustam">@gafrustam</a></span>
    <span class="issues-meta-item">commented 2026-12-22 09:12 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Opened #2546 against <code>upgrade-v0.2.18</code> with a fix for this.</p>
<p>It voids an event that no member of the group passes — when members had weight to measure and none got accepted weight, or when at least one remaining member fails <code>alpha_threshold</code> and none passes — and leaves confirmation weights, ratios and membership unchanged, the way the regular PoC fallback carries the current validators over. Members in maintenance or under a PoC challenge are left out of the decision.</p>
<p>The regression test runs the confirmation events, then the next PoC and the epoch formation: without the fix six of its nine cases halt with <code>no eligible participants for upcoming epoch 2</code>, with the fix all nine form it. Replaying the five latest mainnet events as if no vote arrived, 2–5 of ~21 hosts would survive on preserved nodes alone and hold all the voting power, so the whole event is voided rather than only the empty case.</p>
<p>Happy to reshape it (for instance a minimum weight that must remain) if you'd prefer a different rule.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tcharchian">@tcharchian</a></span>
    <span class="issues-meta-item">commented 2026-12-23 01:25 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@gafrustam thanks for preparing the fix and providing the regression tests.
This is a longstanding issue, and the conditions required to trigger it are unlikely under the current mainnet configuration.
We can include #2546 in v0.2.18 if the remaining review and testing are completed in time. Otherwise, we'll keep it scheduled for v0.2.19. This is not a release blocker for v0.2.18.
cc @pavel-millcreek @ppdevart-a11y </p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/gafrustam">@gafrustam</a></span>
    <span class="issues-meta-item">commented 2026-12-23 06:01 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Thanks. I've updated #2546 to the current <code>upgrade-v0.2.18</code> head. Two things are needed from your side: a maintainer has to approve the CI runs, which have been waiting since the PR was opened, and the PR needs a review from someone with write access. kaileido has already approved it. I'll answer review comments the same day.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2422](https://github.com/gonka-ai/gonka/issues/2422) every hour.
