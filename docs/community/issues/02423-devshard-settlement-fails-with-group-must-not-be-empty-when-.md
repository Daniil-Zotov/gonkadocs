---
title: "#2423 — Devshard settlement fails with "group must not be empty" when it invalidates the last weighted member of the epoch group"
source: https://github.com/gonka-ai/gonka/issues/2423
issue_number: 2423
synced_at: 2026-12-20T22:33:31Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Devshard settlement fails with "group must not be empty" when it invalidates the last weighted member of the epoch group
    <span class="issues-number">#2423</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a> opened 2026-12-09 17:13 UTC</span>
    <span class="issues-meta-item">4 comments</span>
    <span class="issues-meta-item">Updated 2026-12-17 17:26 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span> <span class="issues-label" style="background-color: #c2e0c6; color: #24292f; border-color: #c2e0c6;">Priority: Low</span></div>
</div>

<div class="issues-content" markdown="1">
## Summary

On `upgrade-v0.2.17` (checked at `84a13ec5c`), removing the last member with weight from an epoch group fails in `x/group` with `group must not be empty`, and by then `x/group` has already deleted the member row. **In a devshard settlement this fails the whole tx (code 1): the escrow is not settled and the host does not become INVALID.** This is the intermittent `Settlement failed for escrow N` in `DevshardVersiondAdvancedTests` (`expected: 0` at L376 in the challenge test). The same code is in the mainnet `v0.2.16-post5` source (`9c415b0ab`), `main`, `upgrade-v0.2.18` and `upgrade-v0.2.18-sdk`.

## Where

All links are at `84a13ec5c`.

- In the escrow's own epoch, until the epoch's accounts are settled, a settlement calls `SetParticipant` for the slot hosts it updates, and an error fails the tx ([`msg_server_settle_devshard_escrow.go` L80-L96](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/keeper/msg_server_settle_devshard_escrow.go#L80-L96), [L252-L256](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/keeper/msg_server_settle_devshard_escrow.go#L252-L256)).
- A move to INVALID or INACTIVE ends in `removeFromEpochGroups`, which returns the error of `RemoveMember` ([`participant_status.go` L137-L139](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/keeper/participant_status.go#L137-L139)). `RemoveMember` returns the `x/group` error for the parent group ([`epoch_group.go` L370-L373](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/epochgroup/epoch_group.go#L370-L373)) and only logs it for model sub-groups ([L380-L384](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/epochgroup/epoch_group.go#L380-L384)).
- `x/group` `UpdateGroupMembers` deletes the row ([`gonka-ai/cosmos-sdk` v0.53.3-ps22 `msg_server.go` L171](https://github.com/gonka-ai/cosmos-sdk/blob/a7d51a28ba1f875cf63c885595c2f00d918d5db8/x/group/keeper/msg_server.go#L171)) before the empty-group check ([L204-L206](https://github.com/gonka-ai/cosmos-sdk/blob/a7d51a28ba1f875cf63c885595c2f00d918d5db8/x/group/keeper/msg_server.go#L204-L206)) and does not roll it back ([L1051-L1070](https://github.com/gonka-ai/cosmos-sdk/blob/a7d51a28ba1f875cf63c885595c2f00d918d5db8/x/group/keeper/msg_server.go#L1051-L1070)).

Where the error is ignored, the partial write is committed:

- Confirmation PoC runs in EndBlock without a cache context and drops the error ([`confirmation_poc.go` L525](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/confirmation_poc.go#L525)). When one event fails every member still in the group, the group keeps 0 member rows and a `TotalWeight` equal to the last member's weight, and that member stays ACTIVE. The next epoch formation then halts the chain: #2422.
- For the last member of a model sub-group whose parent group still has other members, the settlement or the event succeeds and the sub-group keeps its old `TotalWeight` with no member rows.

## Observed in CI

`DevshardVersiondAdvancedTests`, branch `upgrade-v0.2.17`, 3 hosts. Of 28 completed Integration runs from 2026-10-22 to 2026-12-09, 7 failed with this error in the settlement tx, in two tests. The run on `84a13ec5c` passed this class.

| Failure (UTC) | Run / job | Commit | Test | Escrow | Height |
|---|---|---|---|---|---|
| 2026-10-23 07:27 | [39911077444](https://github.com/gonka-ai/gonka/actions/runs/39911077444/job/120285990290) | `7bccea1b3` | parallel sessions | 6 | 113 |
| 2026-10-23 08:38 | [39921292468](https://github.com/gonka-ai/gonka/actions/runs/39921292468/job/120318227467) | `f0ccc855b` | invalid inference challenged | 1 | 74 |
| 2026-10-24 04:41 | [40058542586](https://github.com/gonka-ai/gonka/actions/runs/40058542586/job/120774795373) | `361874c7d` | parallel sessions | 2 | 134 |
| 2026-11-04 19:25 | [41885420565](https://github.com/gonka-ai/gonka/actions/runs/41885420565/job/126789623107) | `30ce56788` | parallel sessions | 4 | 136 |
| 2026-11-04 20:00 | [41891705141](https://github.com/gonka-ai/gonka/actions/runs/41891705141/job/126810192269) | `c4d441052` | parallel sessions | 3 | 135 |
| 2026-11-14 00:13 | [43524111606](https://github.com/gonka-ai/gonka/actions/runs/43524111606/job/132241020960) | `aa3c763ab` | parallel sessions | 5 | 136 |
| 2026-12-04 00:02 | [47222277819](https://github.com/gonka-ai/gonka/actions/runs/47222277819/job/144686385511) | `e089cbc71` | parallel sessions | 6 | 137 |

Run 47222277819: 3 hosts with weight 10 each. Each settlement moved one host to INVALID (`statistical_invalidations`):

| Height | Escrow | Host moved to INVALID | Members with weight after the removal | Tx |
|---|---|---|---|---|
| 133 | 2 | `gonka1mxgtq…` | 2 | code 0 |
| 136 | 5 | `gonka1d44jg…` | 1 | code 0 |
| 137 | 6 | `gonka16ke3u…` | 0, rejected by `x/group` | code 1 |

```
"height":"137","txhash":"1BE48430E07883B2…","codespace":"undefined","code":1,"data":"","raw_log":"failed to execute message; message index: 0: failed to update participant gonka16ke3uegjlqy25tuv3gtt8qx7gxqg4yh3kw9jnt: members updated: group must not be empty: invalid value [gonka-ai/cosmos-sdk@v0.53.3-ps19-observability/x/group/keeper/msg_server.go:206]"
java.lang.AssertionError: Settlement failed for escrow 6
```

## Mainnet impact today

None so far.

- Devshard settlement runs on mainnet: all 21 hosts of epoch 482 have settlement stats.
- The trigger needs every other member of the group to lose its weight in the same epoch. In every epoch 384–483 at least 12 members were left after exclusions. The largest single confirmation PoC event in epochs 481–482 removed 7 of 21 hosts. Model sub-groups in epochs 469–483 kept at least 6 member rows.
- CI reaches it with 3 hosts.

## Why the tests don't catch it

- Keeper tests that reach the removal stub `UpdateGroupMembers` with success, so the `x/group` check never runs (for example [`participant_test.go` L157-L160](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/keeper/participant_test.go#L157-L160)). No test contains `group must not be empty`.
- The settlement assertions in `DevshardVersiondAdvancedTests` ([L301-L304](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/testermint/src/test/kotlin/DevshardVersiondAdvancedTests.kt#L301-L304), [L376](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/testermint/src/test/kotlin/DevshardVersiondAdvancedTests.kt#L376)) do not print the `raw_log`.

## Possible fixes

1. In `RemoveMember`, skip the `x/group` update when no other member keeps weight, and keep the status change. Logging the error and continuing is not enough: `x/group` has already deleted the row. With this check the repro passes; 4 keeper tests with strict `GroupKeeper` mocks need an expectation for the extra `GroupMembers` read.
2. Print `settleResp.rawLog` in the two test assertions above.

Related: #2040 changes the same `RemoveMember` line for `unknown member`. With its diff applied, the repro still fails.

## Steps to reproduce

1. Save the test below as `inference-chain/x/inference/keeper/qa_settle_last_member_test.go`. It runs the real `x/group` keeper from the SDK fork on its own store, and commits each settlement only on success, as a tx would.
2. `cd inference-chain && go test ./x/inference/keeper/ -run TestQA_SettlementInvalidatingLastGroupMember -v`
3. Expected: both settlements pass. Actual: the second fails with `failed to update participant gonka1…: members updated: group must not be empty`. If `RemoveMember` only logs the error, the settlement passes but the group is left with 0 member rows and `TotalWeight` 10.

<details><summary>Test code</summary>

```go
package keeper_test

import (
	"context"
	"strconv"
	"testing"
	"time"

	storetypes "cosmossdk.io/store/types"
	"github.com/cosmos/cosmos-sdk/baseapp"
	sdktestutil "github.com/cosmos/cosmos-sdk/testutil"
	sdk "github.com/cosmos/cosmos-sdk/types"
	"github.com/cosmos/cosmos-sdk/types/bech32"
	moduletestutil "github.com/cosmos/cosmos-sdk/types/module/testutil"
	"github.com/cosmos/cosmos-sdk/x/group"
	groupkeeper "github.com/cosmos/cosmos-sdk/x/group/keeper"
	groupmodule "github.com/cosmos/cosmos-sdk/x/group/module"
	grouptestutil "github.com/cosmos/cosmos-sdk/x/group/testutil"
	dcrdsecp "github.com/decred/dcrd/dcrec/secp256k1/v4"
	"github.com/stretchr/testify/require"
	"go.uber.org/mock/gomock"

	"github.com/productscience/inference/x/inference/types"
)

// Accepts any bech32 prefix: the module authority and the hosts can differ in unit tests.
type qaAnyPrefixCodec struct{}

func (qaAnyPrefixCodec) StringToBytes(s string) ([]byte, error) {
	_, bz, err := bech32.DecodeAndConvert(s)
	return bz, err
}
func (qaAnyPrefixCodec) BytesToString(bz []byte) (string, error) {
	return bech32.ConvertAndEncode("gonka", bz)
}

// Two hosts hold weight 10 each in the current epoch group (real x/group keeper).
// Settlement 1 invalidates H1: passes. Settlement 2 invalidates H2, the last
// weighted member: it should pass too, and leave x/group consistent.
func TestQA_SettlementInvalidatingLastGroupMember(t *testing.T) {
	k, ms, ctx, mocks := setupDevshardEscrowTest(t)

	// Real x/group keeper on its own store. gTx is the tx view of that store:
	// settle() commits it together with the inference store, only on success.
	gKey := storetypes.NewKVStoreKey(group.StoreKey)
	gCtx := sdktestutil.DefaultContextWithDB(t, gKey, storetypes.NewTransientStoreKey("qa_t")).Ctx.WithBlockTime(time.Unix(1_700_000_000, 0))
	gTx := gCtx
	ak := grouptestutil.NewMockAccountKeeper(gomock.NewController(t))
	ak.EXPECT().AddressCodec().Return(qaAnyPrefixCodec{}).AnyTimes()
	gk := groupkeeper.NewKeeper(gKey, moduletestutil.MakeTestEncodingConfig(groupmodule.AppModuleBasic{}).Codec,
		baseapp.NewMsgServiceRouter(), ak, group.DefaultConfig())
	mocks.GroupKeeper.EXPECT().UpdateGroupMembers(gomock.Any(), gomock.Any()).DoAndReturn(
		func(_ context.Context, m *group.MsgUpdateGroupMembers) (*group.MsgUpdateGroupMembersResponse, error) {
			return gk.UpdateGroupMembers(gTx, m)
		}).AnyTimes()
	mocks.GroupKeeper.EXPECT().UpdateGroupMetadata(gomock.Any(), gomock.Any()).DoAndReturn(
		func(_ context.Context, m *group.MsgUpdateGroupMetadata) (*group.MsgUpdateGroupMetadataResponse, error) {
			return gk.UpdateGroupMetadata(gTx, m)
		}).AnyTimes()
	mocks.GroupKeeper.EXPECT().GroupMembers(gomock.Any(), gomock.Any()).DoAndReturn(
		func(_ context.Context, r *group.QueryGroupMembersRequest) (*group.QueryGroupMembersResponse, error) {
			return gk.GroupMembers(gTx, r)
		}).AnyTimes()
	mocks.CollateralKeeper.EXPECT().Slash(gomock.Any(), gomock.Any(), gomock.Any(), gomock.Any(), gomock.Any()).Return(sdk.Coin{}, nil).AnyTimes()
	mocks.BankKeeper.EXPECT().SendCoinsFromModuleToAccount(gomock.Any(), gomock.Any(), gomock.Any(), gomock.Any(), gomock.Any()).Return(nil).AnyTimes()
	mocks.BankKeeper.EXPECT().LogSubAccountTransaction(gomock.Any(), gomock.Any(), gomock.Any(), gomock.Any(), gomock.Any(), gomock.Any()).AnyTimes()

	params := types.DefaultParams()
	params.ValidationParams.FalsePositiveRate = types.DecimalFromFloat(0.05)
	require.NoError(t, k.SetParams(ctx, params))

	const epoch = uint64(5)
	keys := make([]*dcrdsecp.PrivateKey, 2)
	hosts := make([]string, 2)
	for i := range keys {
		key, err := dcrdsecp.GeneratePrivateKey()
		require.NoError(t, err)
		keys[i], hosts[i] = key, cosmosAddressFromDcrdKey(key).String()
		setParticipantForDevshardTest(t, k, ctx, hosts[i])
	}
	require.NoError(t, k.SetEffectiveEpochIndex(ctx, epoch))
	setActiveParticipantsForDevshardTest(t, k, ctx, epoch, hosts...)
	created, err := gk.CreateGroup(gCtx, &group.MsgCreateGroup{Admin: k.GetAuthority(),
		Members: []group.MemberRequest{{Address: hosts[0], Weight: "10"}, {Address: hosts[1], Weight: "10"}}})
	require.NoError(t, err)
	k.SetEpochGroupData(ctx, types.EpochGroupData{EpochIndex: epoch, EpochGroupId: created.GroupId, PocStartBlockHeight: epoch * 100, TotalWeight: 20,
		ValidationWeights: []*types.ValidationWeight{{MemberAddress: hosts[0], Weight: 10}, {MemberAddress: hosts[1], Weight: 10}}})

	// Escrow of one host, 2 slots, nonce 40: 20 requests per slot, all invalid.
	settle := func(id uint64, i int) error {
		creator := sdk.AccAddress(make([]byte, 20))
		creator[0] = 0x51
		escrow := types.DevshardEscrow{Creator: creator.String(), Amount: 5_000, Slots: []string{hosts[i], hosts[i]}, EpochIndex: epoch}
		_, err := k.StoreDevshardEscrow(ctx, &escrow, id)
		require.NoError(t, err)
		stats := []*types.DevshardSettlementHostStats{{SlotId: 0, Invalid: 20, Cost: 10}, {SlotId: 1, Invalid: 20, Cost: 10}}
		msg := buildSettlementTestDataWithNonce(t, escrow, []*dcrdsecp.PrivateKey{keys[i], keys[i]}, stats, 0, 40)
		cc, write := ctx.CacheContext()
		var gWrite func()
		gTx, gWrite = gCtx.CacheContext()
		defer func() { gTx = gCtx }()
		_, err = ms.SettleDevshardEscrow(cc, msg)
		if err == nil {
			write()
			gWrite()
		}
		return err
	}
	// x/group stays consistent: member rows add up to the group's TotalWeight.
	groupConsistent := func() {
		res, err := gk.GroupMembers(gCtx, &group.QueryGroupMembersRequest{GroupId: created.GroupId})
		require.NoError(t, err)
		sum := 0
		for _, m := range res.Members {
			w, err := strconv.Atoi(m.Member.Weight)
			require.NoError(t, err)
			sum += w
		}
		info, err := gk.GroupInfo(gCtx, &group.QueryGroupInfoRequest{GroupId: created.GroupId})
		require.NoError(t, err)
		t.Logf("x/group: %d member rows, weight sum %d, TotalWeight %s", len(res.Members), sum, info.Info.TotalWeight)
		require.Equal(t, info.Info.TotalWeight, strconv.Itoa(sum))
	}
	status := func(i int) types.ParticipantStatus {
		p, found := k.GetParticipant(ctx, hosts[i])
		require.True(t, found)
		return p.Status
	}

	require.NoError(t, settle(1, 0))
	require.Equal(t, types.ParticipantStatus_INVALID, status(0))
	groupConsistent()

	err = settle(2, 1)
	t.Logf("settle escrow 2: %v", err)
	require.NoError(t, err) // 84a13ec5c: "failed to update participant …: members updated: group must not be empty"
	e2, _ := k.GetDevshardEscrow(ctx, 2)
	require.True(t, e2.Settled)
	require.Equal(t, types.ParticipantStatus_INVALID, status(1))
	groupConsistent()
}
```

</details>

</div>

---

## 💬 Comments (4)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a></span>
    <span class="issues-meta-item">commented 2026-12-09 17:13 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian fyi, minor</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tcharchian">@tcharchian</a></span>
    <span class="issues-meta-item">commented 2026-12-12 06:23 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>hey @zpoken, do you want to work on this issue? </p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/zpoken">@zpoken</a></span>
    <span class="issues-meta-item">commented 2026-12-12 10:06 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian yes, I will pick up this task.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/zpoken">@zpoken</a></span>
    <span class="issues-meta-item">commented 2026-12-17 17:13 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>https://github.com/gonka-ai/gonka/pull/2483</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2423](https://github.com/gonka-ai/gonka/issues/2423) every hour.
