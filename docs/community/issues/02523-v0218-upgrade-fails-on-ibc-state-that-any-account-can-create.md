---
title: "#2523 — v0.2.18 upgrade fails on IBC state that any account can create"
source: https://github.com/gonka-ai/gonka/issues/2523
issue_number: 2523
synced_at: 2026-12-24T23:35:30Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-closed"><svg viewBox="0 0 16 16"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"/></svg></span>
    v0.2.18 upgrade fails on IBC state that any account can create
    <span class="issues-number">#2523</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Closed</span>
    <span class="issues-meta-item"><a href="https://github.com/gafrustam">@gafrustam</a> opened 2026-12-20 04:46 UTC</span>
    <span class="issues-meta-item">1 comment</span>
    <span class="issues-meta-item">Updated 2026-12-24 00:35 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
### Summary

The v0.2.18 upgrade handler (`upgrade-v0.2.18` at bef5b5d06) runs the ibc-go v11 store migrations: ibc 6 → 8 and transfer 5 → 6. Three kinds of IBC state that v0.2.17 (ibc-go v8.8.0) accepts make the handler return an error or panic. Any account can create each of them before the upgrade height. If one of them is in the store at that height, every node fails the upgrade the same way and the chain halts until a fixed binary is released.

Mainnet has none of this state now. At height 7623526 all 10 channels are OPEN, the only fee-wrapped versions are the two ICA channels 6 and 7, and all 11 denom traces convert. The state can be created at any time before the upgrade height.

### 1. A crafted channel version stops the handler's ICS-29 scan

`unwrapICS29ChannelVersions` (`app/upgrades/v0_2_18/ics29.go`) returns an error, and the handler returns it, when a channel version is a JSON object with a `fee_version` key that it can't use: `fee_version` is not `ics29-1`, `app_version` is missing or empty, or either value is not a string.

The chain doesn't choose channel versions. There are two ways to store such a version on v0.2.17:

- **An x/wasm contract.** The contract returns the version from its channel-open callback (wasmd v0.54.12 `x/wasm/ibc.go:79-88`). The fee middleware passes a version that isn't fee metadata straight to the app (`29-fee/ibc_middleware.go:60-66`), and core stores what the app returned (`04-channel/keeper/handshake.go:90`). `code_upload_access` is `Everybody` on mainnet. An INIT channel is enough; the handshake doesn't have to finish.
- **A counterparty ACK.** On a fee channel opened from Gonka, core stores the version that the counterparty sends in `MsgChannelOpenAck` as is (`handshake.go:282`). The fee middleware reads it with gogoproto jsonpb (`29-fee/types/metadata.go:9`), which also accepts camelCase names. `{"fee_version":"ics29-1","appVersion":"ics20-1"}` passes the handshake, and the handler then fails with `ICS-29 metadata is missing app_version`.

### 2. A channel in FLUSHING or FLUSHCOMPLETE stops the channel migration

ibc-go v11 removed channel upgrades. Its channel migration (`core/04-channel/migrations/v10.MigrateStore`, ibc 7 → 8) returns `channel in state FLUSHING or FLUSHCOMPLETE found` when any channel is in one of these states.

On ibc-go v8 `MsgChannelUpgradeInit` checks the authority, but `MsgChannelUpgradeTry` does not (`core/keeper/msg_server.go:734`, `:783`). It runs the init step itself and moves an OPEN channel to FLUSHING (`04-channel/keeper/upgrade.go:201`, `:219`, `:875`). The sender only needs proofs from the counterparty. With `allowed_clients = ["*"]` the counterparty can be a solo machine client whose key the sender holds. Governance can cancel an upgrade in FLUSHING. In FLUSHCOMPLETE a cancel needs an error receipt proven by the counterparty (`msg_server.go:1036-1037`).

### 3. A denom trace that v11 can't convert makes the transfer migration panic

The v11 transfer migration (`MigrateDenomTraceToDenom`, transfer 5 → 6) rebuilds each stored `DenomTrace` with `ExtractDenomFromPath`. It panics if the result fails `Validate` or gets a different IBC denom.

On v8, receiving a token stores the parsed trace without validating it (`transfer/keeper/relay.go:261-265`). Two denominations that v8 accepts in a packet give traces that v11 rejects:

- `uatom/channel-1`: v8 reads the whole string as a trace path, so the base denomination is empty;
- `!!/07-tendermint-0/uatom`: v8 keeps it as the base, but v11 also treats client ids as hops and reads a hop with the port `!!`, which is not a valid identifier.

`MsgRecvPacket` needs only a proof from the counterparty, so a solo machine counterparty can send any denomination.

### What is verified

On the v0.2.18 code, with the app built and each kind of state written in the v8 encoding (tests in the PR):

- the current handler stops on each version from (1): `unsupported ICS-29 fee_version "ics29-2"` and `ICS-29 metadata is missing app_version`;
- the channel migration returns the error from (2);
- the transfer migration panics on each trace from (3): `base denomination cannot be blank` and `invalid hop source port ID !!`.

How each state is created on v0.2.17 comes from reading the ibc-go v8.8.0 and wasmd v0.54.12 code at the lines above. I did not create it on a running network.

### Fix

#2524 handles all three in the handler before `RunMigrations`, with tests.

</div>

---

## 💬 Comments (1)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/gafrustam">@gafrustam</a></span>
    <span class="issues-meta-item">commented 2026-12-22 04:07 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>A fourth way to halt this upgrade, in the same handler and the same spirit: state any account can create on v0.2.17.</p>
<p>It is not an ibc-go migration. <code>sweepFeeIBCBalance</code> sends <code>GetAllBalances</code> of the <code>feeibc</code> module account to the community pool, but a bank transfer moves only unlocked coins. On v0.2.17 the <code>feeibc</code> address has no account and is not in <code>blockAccAddrs</code>, so any account can create a permanently locked account there with one <code>MsgCreatePermanentLockedAccount</code> (about 0.02 GNK). At the upgrade height the sweep returns <code>insufficient funds</code>, the handler returns the error and every node stops until a fixed binary is released.</p>
<p>Verified on a build of the released v0.2.17 app (the message is accepted and creates the account) and on current mainnet (height 7657874: the address has no account). #2524 fixes it by sweeping <code>SpendableCoins</code>, which leaves a locked balance at the address and also helps if an account is already there.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2523](https://github.com/gonka-ai/gonka/issues/2523) every hour.
