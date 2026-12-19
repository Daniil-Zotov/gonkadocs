---
title: "#2439 — chain CLI: `register-bridge-key-link` reads a `0x`-prefixed Ethereum signature as base64, so the tx is rejected with "eth_signature must be 65 bytes""
source: https://github.com/gonka-ai/gonka/issues/2439
issue_number: 2439
synced_at: 2026-12-19T22:18:58Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    chain CLI: `register-bridge-key-link` reads a `0x`-prefixed Ethereum signature as base64, so the tx is rejected with "eth_signature must be 65 bytes"
    <span class="issues-number">#2439</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a> opened 2026-12-14 12:09 UTC</span>
    <span class="issues-meta-item">2 comments</span>
    <span class="issues-meta-item">Updated 2026-12-16 06:34 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span> <span class="issues-label" style="background-color: #c2e0c6; color: #24292f; border-color: #c2e0c6;">Priority: Low</span></div>
</div>

<div class="issues-content" markdown="1">
**Version:** `upgrade-v0.2.17` `84a13ec5c`, same code on `upgrade-v0.2.18-sdk` `c76bf0206` (client/v2 v2.11.0 there, `fileBinaryValue.Set` unchanged). Checked on testnet-4 with the v0.2.17 node binary, 2026-12-13 10:45-10:56 UTC, re-checked 2026-12-14 11:28 UTC. `MsgRegisterBridgeKeyLink` is new in v0.2.17 (#2096, #2114); mainnet (`v0.2.16-post5`) does not have it yet.

## Summary

- **`inferenced tx inference register-bridge-key-link` does not accept the Ethereum signature in the form a wallet returns it.** `personal_sign` returns `0x` + 130 hex characters; the CLI decodes that string as base64 and puts 99 bytes into `eth_signature`.
- The node rejects the tx in CheckTx: code 18, `eth_signature must be 65 bytes (r || s || v)`. The user did pass 65 bytes, so the error points the wrong way.
- Without `0x` the same signature decodes to 65 bytes and the msg server stores the link. The two public key arguments of the same command accept `0x` (`decodePubKey` strips it, [`bridge_key_link.go` L71](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/types/bridge_key_link.go#L71)).

## Root cause

The command is the autocli entry at [`autocli.go` L505-L508](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/module/autocli.go#L505-L508). autocli parses a `bytes` argument with client/v2 [`fileBinaryValue.Set` L42-L59](https://github.com/cosmos/cosmos-sdk/blob/client/v2.0.0-beta.3/client/v2/autocli/flag/binary.go#L42-L59): a file path, then hex, then base64. Hex fails on the `0x` prefix; `0x` + 130 hex is 132 characters of the base64 alphabet, so base64 succeeds with 99 bytes. autocli sends a dynamicpb message, so the client skips ValidateBasic and the length check ([`message_register_bridge_key_link.go` L44-L45](https://github.com/gonka-ai/gonka/blob/84a13ec5ce35e19c43b7f5da5854e424d03e4c4c/inference-chain/x/inference/types/message_register_bridge_key_link.go#L44-L45)) fires on the node.

## Steps to reproduce

No keys needed, `--generate-only` sends nothing:

```
S=$(printf 'ab%.0s' $(seq 1 65))
inferenced tx inference register-bridge-key-link <eth-pub-key> <gonka-pub-key> 0x$S 1 --from <gonka-address> --chain-id gonka-testnet-4 --generate-only
inferenced tx inference register-bridge-key-link <eth-pub-key> <gonka-pub-key> $S 1 --from <gonka-address> --chain-id gonka-testnet-4 --generate-only
```

The first prints `"eth_signature":"0xabab…ab"` (99 bytes as base64), the second `"eth_signature":"q6ur…q6s="` (65 bytes).

With a real EIP-191 signature over `BridgeKeyLinkSignText` (throwaway keys, nonce 1); CheckTx = the generated tx broadcast unsigned to a testnet-4 node, msg server = `RegisterBridgeKeyLink` at `84a13ec5c` on the same bytes:

| signature argument | `eth_signature` | CheckTx | msg server |
|---|---|---|---|
| `0x` + 130 hex (wallet form) | 99 bytes | code 18 `eth_signature must be 65 bytes (r \|\| s \|\| v)` | not reached |
| 130 hex, no `0x` | 65 bytes | passes ValidateBasic, stops at `no signatures supplied` | link stored, recipient = creator |

## Impact

- **Mainnet impact today:** none, the message ships with v0.2.17.
- After v0.2.17: a user who links from the CLI with the wallet output gets a misleading error. The bridge widget that #2114 serves is a separate path, not covered here. Nothing is stored and no fee is charged (ValidateBasic runs before the ante handler).
- Workaround: pass the signature without `0x`.

The keeper and ValidateBasic tests build `EthSignature` as raw bytes (`bridgeKeyLinkMsg` in `msg_server_register_bridge_key_link_test.go` L192, `make([]byte, 65)` in `message_register_bridge_key_link_test.go`); nothing runs the CLI argument path.

## Suggested fix

1. Accept an optional `0x` on the signature argument (custom command or a pre-parse), require 65 bytes, and name the accepted form in the help and in the error.
2. Regression test: run the command with a `0x` signature and `--generate-only`, assert that `eth_signature` holds 65 bytes.

</div>

---

## 💬 Comments (2)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a></span>
    <span class="issues-meta-item">commented 2026-12-14 12:09 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian severity low, put on v0.2.18. Small change in the chain CLI entry for <code>register-bridge-key-link</code>, fits up-for-grabs.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Ryanchen911">@Ryanchen911</a></span>
    <span class="issues-meta-item">commented 2026-12-15 03:10 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I can pick this up as well. I'll add support for 0x-prefixed signatures while preserving existing input formats, along with CLI regression tests.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2439](https://github.com/gonka-ai/gonka/issues/2439) every hour.
