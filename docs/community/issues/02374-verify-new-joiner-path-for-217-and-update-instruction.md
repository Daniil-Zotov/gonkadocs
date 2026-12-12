---
title: "#2374 — Verify New Joiner Path for 2.17 and update instruction"
source: https://github.com/gonka-ai/gonka/issues/2374
issue_number: 2374
synced_at: 2026-12-12T11:14:12Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-closed"><svg viewBox="0 0 16 16"><path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"/></svg></span>
    Verify New Joiner Path for 2.17 and update instruction
    <span class="issues-number">#2374</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Closed</span>
    <span class="issues-meta-item"><a href="https://github.com/maria-mitina">@maria-mitina</a> opened 2026-12-04 11:25 UTC</span>
    <span class="issues-meta-item">7 comments</span>
    <span class="issues-meta-item">Updated 2026-12-12 01:52 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #4cbc0f; color: #24292f; border-color: #4cbc0f;">up-for-grabs</span></div>
</div>

<div class="issues-content" markdown="1">
Given access to the host in testnet environment, use [our instruction as guidance](https://github.com/gonka-ai/gonka/blob/testnet/main/test-net-cloud/nebius/docs/testnet-2.17-join-instruction-4.md), and bring the given host to the fleet of Testnet4. Testnet4 dashboard will reflect your new host when it has sync'ed here [http://xj7-5.s.filfox.io:19242/dashboard/gonka/validator](http://xj7-5.s.filfox.io:19242/dashboard/gonka/validator)

For fund transfer to the new account reach out to @maria-mitina.

Task:
1. bring the host in the fleet 
2. Sync, confirm block syncing and signing, confirm the participation in POC, cPOC, confirm correct weight distribution after introduction to the fleet. Create a concise report on the outcome and findings. 
3. If there are gaps with the instruciton, update the instruction via a PR to testnet/main and tag @maria-mitina as reviewer. 
4. If there are gaps in [Quickstart](https://gonka.ai/docs/host/quickstart/), report to @maria-mitina and @tcharchian






</div>

---

## 💬 Comments (7)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ismail-akh">@ismail-akh</a></span>
    <span class="issues-meta-item">commented 2026-12-04 12:08 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Happy to take this up</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ismail-akh">@ismail-akh</a></span>
    <span class="issues-meta-item">commented 2026-12-07 11:30 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Ran the new-joiner path twice on the provided filfox host (RTX 3090) against gonka-testnet-4, following <code>test-net-cloud/nebius/docs/testnet-2.17-join-instruction-4.md</code> @ testnet/main.</p>
<ul>
<li><strong>Run 1 (Dec 4):</strong> cold key <code>gonka1c3e69rn6vyjdtfhxgnm2q3c0w4ly3364rfyz43</code>.</li>
<li><strong>Run 2 (Dec 7):</strong> full clean of the host, a fresh cold key <code>gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52</code> and a new consensus key, doc followed verbatim. Every command and its raw output was recorded (see Evidence below).</li>
</ul>
<p><strong>Result: both runs joined and operate. Every gap from run 1 reproduced 1:1 in run 2.</strong></p>
<table>
<thead>
<tr>
<th>Check</th>
<th>Run 1</th>
<th>Run 2</th>
</tr>
</thead>
<tbody>
<tr>
<td>Sync</td>
<td>state sync from h=18000, &lt; 1 min</td>
<td>state sync from h=62000, &lt; 1 min</td>
</tr>
<tr>
<td>Versions</td>
<td>node + api <code>v0.2.17-testnet-6</code>, sha256 match</td>
<td>same</td>
</tr>
<tr>
<td>Registration</td>
<td>on-chain, <code>ACTIVE</code></td>
<td>on-chain, <code>ACTIVE</code> (h=64389)</td>
</tr>
<tr>
<td>PoC</td>
<td>commit stored, no fraud</td>
<td>commit at poc 64600, validated all 5 participants, no fraud</td>
</tr>
<tr>
<td>Weight</td>
<td>18049</td>
<td>18117 (epoch 180)</td>
</tr>
<tr>
<td>First epoch</td>
<td>not in validator set (vp 0 by design)</td>
<td>not in validator set at h=64900, <code>newParticipantsZeroed=1</code></td>
</tr>
<tr>
<td>Signing</td>
<td>from the second epoch, every block</td>
<td>from h=65089, every block (38/38 checked)</td>
</tr>
<tr>
<td>Model</td>
<td>Qwen3-4B answers (<code>"hello from joiner"</code>)</td>
<td>Qwen3-4B answers (<code>"hello from join1"</code>)</td>
</tr>
<tr>
<td>Dashboard</td>
<td>empty until the proxy fix below</td>
<td>empty until the proxy fix below</td>
</tr>
</tbody>
</table>
<p><strong>Gaps in the instruction (blocking):</strong>
1. <strong>Step 13 / quickstart 3.2 <code>register-new-participant</code> doesn't work.</strong> The seed returns <code>410 deprecated ... register on-chain with MsgSubmitNewParticipant</code>. The cold account has to be funded first, then you register with <code>inferenced tx inference submit-new-participant</code>. The <code>onboarding</code> fee group is now enabled, so the tx needs <code>--gas-prices 1ngonka</code> and <code>--gas auto</code>: without a fee it fails with <code>insufficient fee</code>, and with the default 200k gas it fails with <code>out of gas</code> (uses ~600k).
2. <strong>Postgres isn't started.</strong> <code>config.env</code> sets <code>POSTGRES_HOST=postgres</code>, but the compose file set doesn't include <code>docker-compose.postgres.yml</code>, so api logs <code>hostname resolving error: lookup postgres</code>.
3. <strong>The own dashboard stays empty.</strong> Every <code>/chain-api/...</code> and <code>/chain-rpc/...</code> call returns <code>404 Chain API Disabled</code>. In the current compose, <code>proxy</code> is proxy-router and ignores <code>DISABLE_CHAIN_*</code>. Those flags are read by <code>proxy-policy</code> / <code>proxy-policy2</code> (default <code>true</code>), so the override in step 5 has no effect. Setting them in <code>config.env</code> fixes it.</p>
<p><strong>Missing expectation:</strong></p>
<ol>
<li>A new joiner <strong>does not sign during its first epoch.</strong> Validator power is capped at the previous epoch's confirmed weight, which is 0 for a newcomer (<code>newParticipantsZeroed=1</code>). In that epoch DAPI also logs <code>code=1137 signer has no voting power ...</code> as ERROR. Signing starts at the next epoch's <code>set_new_validators</code>. Without a note, joiners will read this as a failure.</li>
</ol>
<p><strong>Stale or inconsistent:</strong></p>
<ol>
<li>The checklist and one expect still say <code>v0.2.16-testnet-5</code> / <code>v0.2.16-testnet-6</code> / <code>upgrades/v0.2.16</code>.</li>
<li>Step cross-references are off by one (warm key, grant, node start), and the step 4 / step 5 references are swapped.</li>
<li>The seed proxy port is given as 8000; the published port is 19242.</li>
<li>The fee groups list is outdated. Enabled groups are now <code>epoch, cosmos, wasm, ibc, onboarding, devshard</code>. The grant step says "typically zero-fee", but without a fee it fails with <code>insufficient fee</code>.</li>
<li>The participant checks use <code>.inferenceUrl</code> on <code>/v1/participants</code>, but the response is <code>{block_height, participants:[{id, url, ...}]}</code>, so the check fails with a jq error.</li>
<li><code>/v1/epochs/current/participants</code> lagged one epoch right after the switch in run 1; <code>/v1/epochs/&lt;n&gt;/participants</code> was correct.</li>
</ol>
<p><strong>New in run 2:</strong></p>
<ol>
<li>Step 7 checks <code>applied_plan/v0.2.16</code>, which returns <code>"height": "0"</code> on testnet-4. The applied upgrade is <code>v0.2.17</code> (h=4612).</li>
<li><code>PUBLIC_URL</code> uniqueness is not enforced on-chain. <code>submit-new-participant</code> with a URL already registered by another participant succeeds, and <code>/v1/participants</code> then lists two participants with the same <code>url</code>. The doc says "must be unique", so the check is fully on the joiner.</li>
</ol>
<p><strong>Not covered:</strong> no cPoC challenge round happened in either run. Classic inference is deprecated (410 → devshard), so the model was checked with a direct chat completion to the node's vLLM, not end-to-end through devshard.</p>
<p>PR with the doc fixes: https://github.com/gonka-ai/gonka/pull/2398</p>
<details>
<summary>Evidence (run 2): registration</summary>


<pre><code>decentai@xj7-5:/srv/dai/gonka/deploy/join$ set -a &amp;&amp; source ./config.env &amp;&amp; set +a; for i in $(seq 1 20); do out=$(docker compose -f docker-compose.yml -f docker-compose.mlnode.yml -f docker-compose.env-override.yml run --rm --no-deps -T api /bin/sh -c &quot;inferenced register-new-participant \$DAPI_API__PUBLIC_URL \$ACCOUNT_PUBKEY --node-address \$DAPI_CHAIN_NODE__SEED_API_URL&quot; 2&gt;&amp;1); echo &quot;$out&quot; | grep -q &quot;status code: 503&quot; || { echo &quot;$out&quot; | grep -v -E &quot;^ ?Container|Network|^  -|^      --|^Usage|^  inferenced|^Flags|^Global Flags|^$&quot;; break; }; sleep 15; done
No consensus key provided, attempting to auto-fetch from chain node...
Successfully auto-fetched and validated consensus key from chain node
Registering new participant:
  Node URL: http://xj7-5.s.filfox.io:19250
  Account Address: gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52
  Account Public Key: ArZ8mJAb0Qr8Rsi8UhuTbj+N3E8eFisDzpouHoBfUpYA
  Validator Consensus Key: UOG2fv7BiRjuQ8tMYAGIA7qd88zIg0ohl60Dy2jvDoQ= (auto-fetched)
  Seed Node Address: http://xj7-5.s.filfox.io:19242
Sending registration request to http://xj7-5.s.filfox.io:19242/v1/participants
Response status code: 410
server returned status 410: {&quot;error&quot;:&quot;deprecated&quot;,&quot;message&quot;:&quot;POST /v1/participants is deprecated; fund your account and register on-chain with MsgSubmitNewParticipant&quot;}

local$ echo 12345678 | inferenced tx inference submit-new-participant http://xj7-5.s.filfox.io:19250 --validator-key UOG2fv7BiRjuQ8tMYAGIA7qd88zIg0ohl60Dy2jvDoQ= --from join1 --keyring-backend file --home ./home --chain-id gonka-testnet-4 --node http://xj7-5.s.filfox.io:19242/chain-rpc/ -y
rpc error: code = NotFound desc = rpc error: code = NotFound desc = account gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52 not found: key not found

local$ echo 12345678 | inferenced tx bank send joiner gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52 1000000000000ngonka --keyring-backend file --home ./home --chain-id gonka-testnet-4 --node http://xj7-5.s.filfox.io:19242/chain-rpc/ --gas-prices 1ngonka -y -o json | jq -c '{code, txhash, raw_log}'
{&quot;code&quot;:0,&quot;txhash&quot;:&quot;F037F8B2989881F16F76DDD17AF06D9B37CD98CB717F272A3A7A7F824507D0FE&quot;,&quot;raw_log&quot;:&quot;&quot;}

local$ inferenced q bank balances gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52 --node http://xj7-5.s.filfox.io:19242/chain-rpc/ -o json | jq -c .
{&quot;balances&quot;:[{&quot;denom&quot;:&quot;ngonka&quot;,&quot;amount&quot;:&quot;1000000000000&quot;}],&quot;pagination&quot;:{&quot;total&quot;:&quot;1&quot;}}

local$ echo 12345678 | inferenced tx inference submit-new-participant http://xj7-5.s.filfox.io:19250 --validator-key UOG2fv7BiRjuQ8tMYAGIA7qd88zIg0ohl60Dy2jvDoQ= --from join1 --keyring-backend file --home ./home --chain-id gonka-testnet-4 --node http://xj7-5.s.filfox.io:19242/chain-rpc/ -y -o json | jq -c '{code, txhash, raw_log}'
{&quot;code&quot;:13,&quot;txhash&quot;:&quot;4870298F2EC022C0DDFC3C2146C2479192D4F1F73531DCE8A0D28E61847FDEB2&quot;,&quot;raw_log&quot;:&quot;insufficient fee: got , required at least 200000ngonka (gas=200000, min_gas_price=1ngonka): insufficient fee&quot;}

local$ echo 12345678 | inferenced tx inference submit-new-participant http://xj7-5.s.filfox.io:19250 --validator-key UOG2fv7BiRjuQ8tMYAGIA7qd88zIg0ohl60Dy2jvDoQ= --from join1 --keyring-backend file --home ./home --chain-id gonka-testnet-4 --node http://xj7-5.s.filfox.io:19242/chain-rpc/ --gas-prices 1ngonka -y -o json | jq -c '{code, txhash, raw_log}'
{&quot;code&quot;:0,&quot;txhash&quot;:&quot;F0E5CC1FC59D53CEBF19D40F079D409C9F1B8F612DF018100BD9AE2B801C66E7&quot;,&quot;raw_log&quot;:&quot;&quot;}

local$ inferenced q tx F0E5CC1FC59D53CEBF19D40F079D409C9F1B8F612DF018100BD9AE2B801C66E7 --node http://xj7-5.s.filfox.io:19242/chain-rpc/ -o json | jq -c '{height, code, gas_wanted, gas_used, raw_log}'
{&quot;height&quot;:&quot;64382&quot;,&quot;code&quot;:11,&quot;gas_wanted&quot;:&quot;200000&quot;,&quot;gas_used&quot;:&quot;594810&quot;,&quot;raw_log&quot;:&quot;out of gas in location: fee_group_extra; gasWanted: 200000, gasUsed: 594810: out of gas&quot;}

local$ echo 12345678 | inferenced tx inference submit-new-participant http://xj7-5.s.filfox.io:19250 --validator-key UOG2fv7BiRjuQ8tMYAGIA7qd88zIg0ohl60Dy2jvDoQ= --from join1 --keyring-backend file --home ./home --chain-id gonka-testnet-4 --node http://xj7-5.s.filfox.io:19242/chain-rpc/ --gas-prices 1ngonka --gas auto --gas-adjustment 1.5 -y -o json 2&gt;&amp;1 | grep -v '^gas estimate' | jq -c '{code, txhash, raw_log}'
{&quot;code&quot;:0,&quot;txhash&quot;:&quot;3CCA4C94C942450E222216E09461B32416A6BF50F950B23DC99D75F4909C3155&quot;,&quot;raw_log&quot;:&quot;&quot;}

local$ inferenced q tx 3CCA4C94C942450E222216E09461B32416A6BF50F950B23DC99D75F4909C3155 --node http://xj7-5.s.filfox.io:19242/chain-rpc/ -o json | jq -c '{height, code, gas_wanted, gas_used, raw_log}'
{&quot;height&quot;:&quot;64389&quot;,&quot;code&quot;:0,&quot;gas_wanted&quot;:&quot;862203&quot;,&quot;gas_used&quot;:&quot;599136&quot;,&quot;raw_log&quot;:&quot;&quot;}

local$ curl -sS http://xj7-5.s.filfox.io:19242/chain-api/productscience/inference/inference/participant/gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52 | jq -c '.participant | {index, inference_url, status, validator_key}'
{&quot;index&quot;:&quot;gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52&quot;,&quot;inference_url&quot;:&quot;http://xj7-5.s.filfox.io:19250&quot;,&quot;status&quot;:&quot;ACTIVE&quot;,&quot;validator_key&quot;:&quot;UOG2fv7BiRjuQ8tMYAGIA7qd88zIg0ohl60Dy2jvDoQ=&quot;}

local$ echo 12345678 | inferenced tx inference grant-ml-ops-permissions join1 gonka162g3km4npl03gk7drz9taujz53kppesvfzs3nk --from join1 --keyring-backend file --home ./home --chain-id gonka-testnet-4 --node http://xj7-5.s.filfox.io:19242/chain-rpc/ -y
Detected chain-id: gonka-testnet-4
Including new feegrant allowance from cold to warm in this transaction.
Usage:
  inferenced tx inference grant-ml-ops-permissions &lt;account-key-name&gt; &lt;ml-operational-address&gt; [flags]

Flags:
  -a, --account-number uint         The account number of the signing account (offline mode only)
      --aux                         Generate aux signer data instead of sending a tx
  -b, --broadcast-mode string       Transaction broadcasting mode (sync|async) (default &quot;sync&quot;)
      --chain-id string             The network chain ID (default &quot;inference&quot;)
      --dry-run                     ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it (when enabled, the local Keybase is not accessible)
      --fee-granter string          Fee granter grants fees for the transaction
      --fee-payer string            Fee payer pays fees for the transaction instead of deducting from the signer
      --fees string                 Fees to pay along with transaction; eg: 10uatom
      --from string                 Name or address of private key with which to sign
      --gas string                  gas limit to set per-transaction; set to &quot;auto&quot; to calculate sufficient gas automatically. Note: &quot;auto&quot; option doesn't always report accurate results. Set a valid coin value to adjust the result. Can be used instead of &quot;fees&quot;. (default 200000)
      --gas-adjustment float        adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string           Gas prices in decimal format to determine the transaction fee (e.g. 0.1uatom)
      --generate-only               Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase only accessed when providing a key name)
  -h, --help                        help for grant-ml-ops-permissions
      --keyring-backend string      Select keyring's backend (os|file|kwallet|pass|test|memory) (default &quot;test&quot;)
      --keyring-dir string          The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                      Use a connected Ledger device
      --node string                 &lt;host&gt;:&lt;port&gt; to CometBFT rpc interface for this chain (default &quot;tcp://localhost:26657&quot;)
      --note string                 Note to add a description to the transaction (previously --memo)
      --offline                     Offline mode (does not allow any online functionality)
  -o, --output string               Output format (text|json) (default &quot;json&quot;)
  -s, --sequence uint               The sequence number of the signing account (offline mode only)
      --sign-mode string            Choose sign mode (direct|amino-json|direct-aux|textual), this is an advanced feature
      --timeout-duration duration   TimeoutDuration is the duration the transaction will be considered valid in the mempool. The transaction's unordered nonce will be set to the time of transaction creation + the duration value passed. If the transaction is still in the mempool, and the block time has passed the time of submission + TimeoutTimestamp, the transaction will be rejected.
      --timeout-height uint         DEPRECATED: Please use --timeout-duration instead. Set a block timeout height to prevent the tx from being committed past a certain height
      --tip string                  Tip is the amount that is going to be transferred to the fee payer on the target chain. This flag is only valid when used with --aux, and is ignored if the target chain didn't enable the TipDecorator
      --unordered                   Enable unordered transaction delivery; must be used in conjunction with --timeout-duration
  -y, --yes                         Skip tx broadcasting prompt confirmation

Global Flags:
      --home string         directory for config and data (default &quot;/Users/d.b./.inference&quot;)
      --log_format string   The logging format (json|plain) (default &quot;plain&quot;)
      --log_level string    The logging level (trace|debug|info|warn|error|fatal|panic|disabled or '*:&lt;level&gt;,&lt;key&gt;:&lt;level&gt;') (default &quot;info&quot;)
      --log_no_color        Disable colored logs
      --trace               print out full stack trace on errors

transaction failed on broadcast with code 13: insufficient fee: got , required at least 200000ngonka (gas=200000, min_gas_price=1ngonka): insufficient fee

local$ echo 12345678 | inferenced tx inference grant-ml-ops-permissions join1 gonka162g3km4npl03gk7drz9taujz53kppesvfzs3nk --from join1 --keyring-backend file --home ./home --chain-id gonka-testnet-4 --node http://xj7-5.s.filfox.io:19242/chain-rpc/ --gas-prices 1ngonka --gas 2000000 -y 2&gt;&amp;1 | grep -v -E '^Detected|^Including'
Transaction sent with hash: 0F2B8C50071A5EF504D05EF08F3F449EF32E212269B4153D3825F8A3EE5CE8FB
Waiting for transaction to be included in a block...
.
Transaction confirmed successfully!
Block height: 64397

local$ inferenced q tx 0F2B8C50071A5EF504D05EF08F3F449EF32E212269B4153D3825F8A3EE5CE8FB --node http://xj7-5.s.filfox.io:19242/chain-rpc/ -o json | jq -c '{height, code, gas_wanted, gas_used, raw_log}'
{&quot;height&quot;:&quot;64397&quot;,&quot;code&quot;:0,&quot;gas_wanted&quot;:&quot;2000000&quot;,&quot;gas_used&quot;:&quot;772124&quot;,&quot;raw_log&quot;:&quot;&quot;}
</code></pre>

</details>

<details>
<summary>Evidence (run 2): postgres and dashboard after step 15 as written, then the fixes</summary>


<pre><code>decentai@xj7-5:/srv/dai/gonka/deploy/join$ set -a &amp;&amp; source ./config.env &amp;&amp; set +a; docker compose -f docker-compose.yml -f docker-compose.mlnode.yml -f docker-compose.env-override.yml up -d 2&gt;&amp;1 | grep -v -E &quot;Creating|Starting|Waiting|Healthy&quot;
 Container tmkms  Running
 Container node  Running
 Container join-inference-1  Created
 Container join-mlnode-308-1  Created
 Container explorer  Created
 Container api  Created
 Container edge-api  Created
 Container proxy  Created
 Container versiond  Created
 Container bridge  Created
 Container join-proxy-policy-1  Created
 Container join-proxy-policy2-1  Created
 Container api  Started
 Container join-inference-1  Started
 Container edge-api  Started
 Container explorer  Started
 Container proxy  Started
 Container join-mlnode-308-1  Started
 Container versiond  Started
 Container bridge  Started
 Container join-proxy-policy2-1  Started
 Container join-proxy-policy-1  Started

decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker logs api 2&gt;&amp;1 | grep -i -E &quot;postgres&quot; | head -5
2026/12/07 10:11:23 WARN PostgreSQL connection failed, will retry lazily on Store subsystem=PayloadStorage host=postgres error=&quot;ping postgres: failed to connect to `user=payloads database=payloads`:\n\thostname resolving error: lookup postgres on 127.0.0.11:53: server misbehaving\n\tlookup postgres on 127.0.0.11:53: server misbehaving&quot;

decentai@xj7-5:/srv/dai/gonka/deploy/join$ curl -sS -w &quot;\nHTTP %{http_code}\n&quot; http://127.0.0.1:8000/chain-api/cosmos/base/tendermint/v1beta1/blocks/latest | head -c 300; curl -sS -w &quot;\nHTTP %{http_code}\n&quot; http://127.0.0.1:8000/chain-rpc/status | head -c 300
Chain API Disabled
HTTP 404
Chain RPC Disabled
HTTP 404

decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker exec proxy env | grep -E &quot;^DISABLE_CHAIN&quot;; docker exec join-proxy-policy-1 env | grep -E &quot;^DISABLE_CHAIN&quot;
DISABLE_CHAIN_GRPC=false
DISABLE_CHAIN_RPC=false
DISABLE_CHAIN_API=false
DISABLE_CHAIN_GRPC=true
DISABLE_CHAIN_API=true
DISABLE_CHAIN_RPC=true

decentai@xj7-5:/srv/dai/gonka/deploy/join$ set -a &amp;&amp; source ./config.env &amp;&amp; set +a; docker compose -f docker-compose.yml -f docker-compose.mlnode.yml -f docker-compose.postgres.yml -f docker-compose.env-override.yml up -d postgres 2&gt;&amp;1 | grep -v Waiting; sleep 20; docker restart api; sleep 40; docker logs --since 60s api 2&gt;&amp;1 | grep -i postgres | head -3
 Container postgres  Creating
 Container postgres  Created
 Container postgres  Starting
 Container postgres  Started
api
2026/12/07 10:14:03 INFO PostgreSQL storage initialized subsystem=PayloadStorage
2026/12/07 10:14:03 INFO Using PostgreSQL with file fallback subsystem=PayloadStorage host=postgres

decentai@xj7-5:/srv/dai/gonka/deploy/join$ printf &quot;export DISABLE_CHAIN_API=\&quot;false\&quot;\nexport DISABLE_CHAIN_RPC=\&quot;false\&quot;\nexport DISABLE_CHAIN_GRPC=\&quot;false\&quot;\n&quot; &gt;&gt; config.env; tail -3 config.env; set -a &amp;&amp; source ./config.env &amp;&amp; set +a; docker compose -f docker-compose.yml -f docker-compose.mlnode.yml -f docker-compose.postgres.yml -f docker-compose.env-override.yml up -d --no-deps proxy-policy proxy-policy2 2&gt;&amp;1 | grep -v Waiting; sleep 15; docker exec join-proxy-policy-1 env | grep -E &quot;^DISABLE_CHAIN&quot;; curl -sS -w &quot;\nHTTP %{http_code}\n&quot; http://xj7-5.s.filfox.io:19250/chain-api/cosmos/staking/v1beta1/validators | jq -c &quot;[.validators[]? | {moniker: .description.moniker, tokens}]&quot; 2&gt;/dev/null || true
export DISABLE_CHAIN_API=&quot;false&quot;
export DISABLE_CHAIN_RPC=&quot;false&quot;
export DISABLE_CHAIN_GRPC=&quot;false&quot;
 Container join-proxy-policy2-1  Recreate
 Container join-proxy-policy-1  Recreate
 Container join-proxy-policy-1  Recreated
 Container join-proxy-policy2-1  Recreated
 Container join-proxy-policy-1  Starting
 Container join-proxy-policy2-1  Starting
 Container join-proxy-policy2-1  Started
 Container join-proxy-policy-1  Started
DISABLE_CHAIN_GRPC=false
DISABLE_CHAIN_API=false
DISABLE_CHAIN_RPC=false
[{&quot;moniker&quot;:&quot;gonkavaloper19j7at44zk0z5n4cefvafz4l2m0pj6k565wdjhd&quot;,&quot;tokens&quot;:&quot;16634&quot;},{&quot;moniker&quot;:&quot;gonkavaloper1ty5ad9j2dp4x5p9a3e4rlq9sp2hknswp3un4ww&quot;,&quot;tokens&quot;:&quot;17493&quot;},{&quot;moniker&quot;:&quot;gonkavaloper1te7uryaf5vdyh4vwk9uqvt8spjq0ataldjp4qp&quot;,&quot;tokens&quot;:&quot;18438&quot;},{&quot;moniker&quot;:&quot;testnet-genesis&quot;,&quot;tokens&quot;:&quot;17376&quot;}]
</code></pre>

</details>

<details>
<summary>Evidence (run 2): stale checks in steps 3, 7, 13</summary>


<pre><code>decentai@xj7-5:/srv/dai/gonka/deploy/join$ export NODE=http://xj7-5.s.filfox.io:19242/; curl -sS &quot;$NODE/v1/participants&quot; | jq '.[] | select(.inferenceUrl | contains(&quot;xj7-5.s.filfox.io:19250&quot;))'
jq: error (at &lt;stdin&gt;:1): Cannot index number with string &quot;inferenceUrl&quot;

decentai@xj7-5:/srv/dai/gonka/deploy/join$ export NODE=http://xj7-5.s.filfox.io:19242/; curl -sS &quot;$NODE/chain-api/productscience/inference/inference/params&quot; | jq '.params.fee_params | {min_gas_price_ngonka, enabled_fee_groups, groups: [.groups[]? | {name, min_gas_price}]}'
{
  &quot;min_gas_price_ngonka&quot;: &quot;0&quot;,
  &quot;enabled_fee_groups&quot;: [
    &quot;epoch&quot;,
    &quot;cosmos&quot;,
    &quot;wasm&quot;,
    &quot;ibc&quot;,
    &quot;onboarding&quot;,
    &quot;devshard&quot;
  ],
  &quot;groups&quot;: [
    {
      &quot;name&quot;: &quot;epoch&quot;,
      &quot;min_gas_price&quot;: &quot;1&quot;
    },
    {
      &quot;name&quot;: &quot;cosmos&quot;,
      &quot;min_gas_price&quot;: &quot;1&quot;
    },
    {
      &quot;name&quot;: &quot;wasm&quot;,
      &quot;min_gas_price&quot;: &quot;1000&quot;
    },
    {
      &quot;name&quot;: &quot;ibc&quot;,
      &quot;min_gas_price&quot;: &quot;1000&quot;
    },
    {
      &quot;name&quot;: &quot;onboarding&quot;,
      &quot;min_gas_price&quot;: &quot;1&quot;
    },
    {
      &quot;name&quot;: &quot;devshard&quot;,
      &quot;min_gas_price&quot;: &quot;1&quot;
    }
  ]
}

decentai@xj7-5:/srv/dai/gonka/deploy/join$ for i in $(seq 1 20); do c=$(curl -s -o /tmp/p.json -w &quot;%{http_code}&quot; http://xj7-5.s.filfox.io:19242/v1/participants); [ &quot;$c&quot; = 200 ] &amp;&amp; break; sleep 10; done; jq -c &quot;{block_height, participants: [.participants[] | {id, url}]}&quot; /tmp/p.json
{&quot;block_height&quot;:64449,&quot;participants&quot;:[{&quot;id&quot;:&quot;gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52&quot;,&quot;url&quot;:&quot;http://xj7-5.s.filfox.io:19250&quot;},{&quot;id&quot;:&quot;gonka19j7at44zk0z5n4cefvafz4l2m0pj6k56gwu4qq&quot;,&quot;url&quot;:&quot;http://xj7-5.s.filfox.io:19244&quot;},{&quot;id&quot;:&quot;gonka1ty5ad9j2dp4x5p9a3e4rlq9sp2hknswpduzjer&quot;,&quot;url&quot;:&quot;http://xj7-5.s.filfox.io:19252&quot;},{&quot;id&quot;:&quot;gonka1te7uryaf5vdyh4vwk9uqvt8spjq0atal3jsjhv&quot;,&quot;url&quot;:&quot;http://xj7-5.s.filfox.io:19246&quot;},{&quot;id&quot;:&quot;gonka1c3e69rn6vyjdtfhxgnm2q3c0w4ly3364rfyz43&quot;,&quot;url&quot;:&quot;http://xj7-5.s.filfox.io:19250&quot;},{&quot;id&quot;:&quot;gonka1ux0wfcw66rfnzgevkurhq6ln3j2dhzx34zq0u3&quot;,&quot;url&quot;:&quot;http://xj7-5.s.filfox.io:19242&quot;}]}

local$ curl -sS &quot;http://xj7-5.s.filfox.io:19242/v1/participants&quot; | jq '.[] | select(.inferenceUrl == &quot;http://xj7-5.s.filfox.io:19250&quot;)'
jq: error (at &lt;stdin&gt;:1): Cannot index number with string &quot;inferenceUrl&quot;

decentai@xj7-5:/srv/dai/gonka/deploy/join$ export NODE_RPC=http://xj7-5.s.filfox.io:19242/chain-rpc/; export NODE=http://xj7-5.s.filfox.io:19242/; curl -sS &quot;$NODE_RPC/status&quot; | jq &quot;.result.sync_info.latest_block_height&quot;; curl -sS &quot;${NODE}chain-api/cosmos/upgrade/v1beta1/applied_plan/v0.2.16&quot; | jq; curl -sS &quot;${NODE}chain-api/cosmos/upgrade/v1beta1/applied_plan/v0.2.17&quot; | jq; curl -sS &quot;${NODE}chain-api/cosmos/upgrade/v1beta1/current_plan&quot; | jq
&quot;62141&quot;
{
  &quot;height&quot;: &quot;0&quot;
}
{
  &quot;height&quot;: &quot;4612&quot;
}
{
  &quot;plan&quot;: null
}
</code></pre>

</details>

<details>
<summary>Evidence (run 2): sync, PoC, first epoch, then signing</summary>


<pre><code>decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker exec node wget -qO- http://127.0.0.1:26657/status | jq &quot;.result.sync_info | {catching_up, latest_block_height}&quot;; curl -sS &quot;http://xj7-5.s.filfox.io:19242/chain-rpc/status&quot; | jq -r &quot;.result.sync_info.latest_block_height&quot;
{
  &quot;catching_up&quot;: false,
  &quot;latest_block_height&quot;: &quot;62169&quot;
}
62169

decentai@xj7-5:/srv/dai/gonka/deploy/join$ curl -sS http://127.0.0.1:8000/v1/versions | jq &quot;{node:.node_version.version, api:.api_version.version}&quot;; docker logs api 2&gt;&amp;1 | grep -c &quot;insufficient fee&quot;
{
  &quot;node&quot;: &quot;v0.2.17-testnet-6&quot;,
  &quot;api&quot;: &quot;v0.2.17-testnet-6&quot;
}
0

decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker logs api 2&gt;&amp;1 | grep -E &quot;StoreCommit|PoCV2StoreCommit|Submitting validation|fraudDetected=true&quot; | grep -v DEBUG | head -12
2026/12/07 10:28:53 INFO CommitWorker: measured StoreCommit intrinsic gas subsystem=PoC pocHeight=64600 models=1 simulated=702049 intrinsic=101949 rate=100 base=500000 gasPerNew=100000
2026/12/07 10:34:33 INFO ValidatedArtifactsV2-callback. Submitting validation subsystem=PoC participant=gonka1ux0wfcw66rfnzgevkurhq6ln3j2dhzx34zq0u3 modelId=Qwen/Qwen3-4B-Instruct-2507 validatedWeight=20 fraudDetected=false
2026/12/07 10:34:34 INFO ValidatedArtifactsV2-callback. Submitting validation subsystem=PoC participant=gonka1ty5ad9j2dp4x5p9a3e4rlq9sp2hknswpduzjer modelId=Qwen/Qwen3-4B-Instruct-2507 validatedWeight=20 fraudDetected=false
2026/12/07 10:34:34 INFO ValidatedArtifactsV2-callback. Submitting validation subsystem=PoC participant=gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52 modelId=Qwen/Qwen3-4B-Instruct-2507 validatedWeight=20 fraudDetected=false
2026/12/07 10:34:35 INFO ValidatedArtifactsV2-callback. Submitting validation subsystem=PoC participant=gonka1te7uryaf5vdyh4vwk9uqvt8spjq0atal3jsjhv modelId=Qwen/Qwen3-4B-Instruct-2507 validatedWeight=20 fraudDetected=false

decentai@xj7-5:/srv/dai/gonka/deploy/join$ curl -s http://127.0.0.1:8000/chain-api/productscience/inference/inference/epoch_group_data/180 | jq -c &quot;[.epoch_group_data.validation_weights[] | {member_address, weight}]&quot;
[{&quot;member_address&quot;:&quot;gonka19j7at44zk0z5n4cefvafz4l2m0pj6k56gwu4qq&quot;,&quot;weight&quot;:&quot;16634&quot;},{&quot;member_address&quot;:&quot;gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52&quot;,&quot;weight&quot;:&quot;18117&quot;},{&quot;member_address&quot;:&quot;gonka1te7uryaf5vdyh4vwk9uqvt8spjq0atal3jsjhv&quot;,&quot;weight&quot;:&quot;18519&quot;},{&quot;member_address&quot;:&quot;gonka1ty5ad9j2dp4x5p9a3e4rlq9sp2hknswpduzjer&quot;,&quot;weight&quot;:&quot;17577&quot;},{&quot;member_address&quot;:&quot;gonka1ux0wfcw66rfnzgevkurhq6ln3j2dhzx34zq0u3&quot;,&quot;weight&quot;:&quot;17509&quot;}]

decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker exec node wget -qO- &quot;http://127.0.0.1:26657/validators?height=64900&amp;per_page=100&quot; | jq -c &quot;{block_height:.result.block_height, validators:[.result.validators[] | {pub_key:.pub_key.value, voting_power}]}&quot;
{&quot;block_height&quot;:&quot;64900&quot;,&quot;validators&quot;:[{&quot;pub_key&quot;:&quot;K8q3efPNiZiD3b3xQLXxKoSCjiJtZAt88fP8U7qwkVw=&quot;,&quot;voting_power&quot;:&quot;18452&quot;},{&quot;pub_key&quot;:&quot;Cjx8VtJcwD3bi/tFWWYByhkA0ywLCzBS3y1akFS01gY=&quot;,&quot;voting_power&quot;:&quot;17577&quot;},{&quot;pub_key&quot;:&quot;2p4KNPL481H6xuavebxh8zbzRAtm1b7s2Fr4xON+NBM=&quot;,&quot;voting_power&quot;:&quot;17376&quot;},{&quot;pub_key&quot;:&quot;miBGPmdDtnte3rKsEl56lxR+flM0XOUBKFBj1tO2h/8=&quot;,&quot;voting_power&quot;:&quot;16634&quot;}]}

decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker logs node 2&gt;&amp;1 | grep -E &quot;confirmed weight cap&quot; | tail -2 | sed &quot;s/\x1b\[[0-9;]*m//g&quot;
10:38AM INF Previous-epoch confirmed weight cap applied existingParticipantsClamped=2 module=x/inference newParticipantsZeroed=1 participantCount=5 previousEpochIndex=179 subsystem=PoC
11:10AM INF Previous-epoch confirmed weight cap applied existingParticipantsClamped=0 module=x/inference newParticipantsZeroed=0 participantCount=5 previousEpochIndex=180 subsystem=PoC

decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker logs api 2&gt;&amp;1 | grep -E &quot;code=1137&quot; | head -4
2026/12/07 10:35:03 ERROR Broadcast failed subsystem=Messages code=1137 rawLog=&quot;signer has no voting power for any submitted model in stage snapshot: illegal state for the operation requested&quot; tx_id=e7e11167-508d-408a-ae98-e0ab4e99043f msgCount=1 attempt=0 gasWanted=300000
2026/12/07 10:35:03 WARN Non-retryable business error, failing immediately subsystem=Messages tx_id=e7e11167-508d-408a-ae98-e0ab4e99043f code=1137 codespace=inference rawLog=&quot;signer has no voting power for any submitted model in stage snapshot: illegal state for the operation requested&quot;
2026/12/07 10:35:03 ERROR Failed to hand off aggregated validation V2 to TxManager subsystem=Messages error=&quot;transaction D952A83291FD02202E7E423E9845A719EC66BEAB74B9C6F2769583741F8481CB failed: code=1137, codespace=inference, log=signer has no voting power for any submitted model in stage snapshot: illegal state for the operation requested&quot; error-type=*tx_manager.TransactionError
2026/12/07 10:50:23 ERROR Broadcast failed subsystem=Messages code=1137 rawLog=&quot;signer has no voting power for any submitted model in stage snapshot: illegal state for the operation requested&quot; tx_id=c78c3d7a-1cb6-451a-abbb-087ff8c4a2fc msgCount=1 attempt=0 gasWanted=300000

decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker exec node wget -qO- http://127.0.0.1:26657/status | jq -r &quot;.result.validator_info | {address, pub_key: .pub_key.value, voting_power}&quot;
{
  &quot;address&quot;: &quot;76379BD47BC76764F19DB9D4E8CE1039392BAB83&quot;,
  &quot;pub_key&quot;: &quot;UOG2fv7BiRjuQ8tMYAGIA7qd88zIg0ohl60Dy2jvDoQ=&quot;,
  &quot;voting_power&quot;: &quot;3623&quot;
}

decentai@xj7-5:/srv/dai/gonka/deploy/join$ A=$(docker exec node wget -qO- http://127.0.0.1:26657/status | jq -r .result.validator_info.address); H=$(docker exec node wget -qO- http://127.0.0.1:26657/status | jq -r .result.sync_info.latest_block_height); s=0; m=0; for h in $(seq 65080 $H); do if docker exec node wget -qO- &quot;http://127.0.0.1:26657/commit?height=$h&quot; | jq -e --arg a $A &quot;[.result.signed_header.commit.signatures[].validator_address] | index(\$a)&quot; &gt;/dev/null; then s=$((s+1)); [ -z &quot;$first&quot; ] &amp;&amp; first=$h; else m=$((m+1)); fi; done; echo &quot;range=65080..$H signed=$s not_signed=$m first_signed=$first&quot;
range=65080..65126 signed=38 not_signed=9 first_signed=65089

decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker exec api wget -qO- --header &quot;Content-Type: application/json&quot; --post-data &quot;{\&quot;model\&quot;:\&quot;Qwen/Qwen3-4B-Instruct-2507\&quot;,\&quot;messages\&quot;:[{\&quot;role\&quot;:\&quot;user\&quot;,\&quot;content\&quot;:\&quot;Reply exactly: hello from join1\&quot;}],\&quot;max_tokens\&quot;:10}&quot; http://inference:5000/v1/chat/completions | jq -c &quot;{model, content: .choices[0].message.content, usage}&quot;
{&quot;model&quot;:&quot;Qwen/Qwen3-4B-Instruct-2507&quot;,&quot;content&quot;:&quot;hello from join1&quot;,&quot;usage&quot;:{&quot;prompt_tokens&quot;:15,&quot;total_tokens&quot;:20,&quot;completion_tokens&quot;:5,&quot;prompt_tokens_details&quot;:null,&quot;completion_tokens_details&quot;:null}}
</code></pre>

</details>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ismail-akh">@ismail-akh</a></span>
    <span class="issues-meta-item">commented 2026-12-07 11:38 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Follow-up to the report above.</p>
<p><strong>Quickstart gaps</strong> — @maria-mitina @tcharchian (https://gonka.ai/docs/host/quickstart/, section 3):
1. <strong>3.2 <code>register-new-participant</code> returns 410 on a v0.2.17 seed:</strong> <code>POST /v1/participants is deprecated; fund your account and register on-chain with MsgSubmitNewParticipant</code>. The quickstart presents it as the main path (expected output <code>Account balance: 0</code>), so it will stop working once the network runs this version. The on-chain path needs the cold account funded first (otherwise <code>account ... not found</code>).
2. <strong>The manual <code>submit-new-participant</code> command has no fee flags.</strong> With the <code>onboarding</code> fee group enabled (as on gonka-testnet-4) it fails with <code>insufficient fee</code>, and with the default 200k gas it fails with <code>out of gas</code> (~600k used). <code>--gas-prices 1ngonka --gas auto --gas-adjustment 1.5</code> works. The note "Registration stays free ... the onboarding fee group is disabled" no longer holds where that group is on.</p>
<p>Raw output for both is in the "registration" evidence block of the report above.</p>
<p><strong>Remaining checks from the task:</strong>
- <strong>Seed dashboard:</strong> the new host shows on http://xj7-5.s.filfox.io:19242/dashboard/gonka/validator as <code>gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52</code>, compute power 3,623 (20.52%), 0 missed blocks, 100% uptime.
- <strong>cPoC:</strong> a confirmation PoC ran in both epochs (trigger 64750 in epoch 180, 65136 in epoch 181) and completed. In epoch 181 the host's <code>confirmation_weight</code> is 18117, equal to its PoC weight, so the full weight was confirmed.
- <strong>Weight distribution:</strong> in epoch 181 the host's share is the same in the epoch group, in the CometBFT validator set and on the dashboard (3623 of 17655 = 20.52%). That matches its share of confirmed weight (18117 of 88289 = 20.52%), and every member is scaled the same way.</p>
<details>
<summary>Evidence: cPoC and weights</summary>


<pre><code>decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker logs api 2&gt;&amp;1 | grep -E &quot;Confirmation PoC|confirmation&quot; | grep -v -E &quot;DEBUG|Setting node status&quot; | grep -E &quot;trigger_height=65136|65136&quot; | head -12
2026/12/07 11:18:11 INFO Confirmation PoC generation starting subsystem=PoC trigger_height=65136 block_hash=aaa67b7d5b952940b65e32b587617a8ad4354330c56da7245a3a55a0dea22f2b
2026/12/07 11:23:26 INFO Confirmation PoC: initiating validation transition subsystem=PoC trigger_height=65136 exchange_end=65215 validation_starts_at=65220
2026/12/07 11:23:53 INFO Confirmation PoC validation starting subsystem=PoC trigger_height=65136 poc_seed_block_hash=aaa67b7d5b952940b65e32b587617a8ad4354330c56da7245a3a55a0dea22f2b
2026/12/07 11:27:26 INFO Confirmation PoC completed subsystem=PoC trigger_height=65136

decentai@xj7-5:/srv/dai/gonka/deploy/join$ docker logs api 2&gt;&amp;1 | grep -i -E &quot;confirmation.*(commit|submit|validat)&quot; | grep -v DEBUG | tail -8
2026/12/07 10:49:06 INFO Confirmation PoC: initiating validation transition subsystem=PoC trigger_height=64750 exchange_end=64829 validation_starts_at=64834
2026/12/07 10:49:33 INFO Confirmation PoC validation starting subsystem=PoC trigger_height=64750 poc_seed_block_hash=e55dc679abdbf0e26facb1339b58a03b0615fa0fd085730692a45e5b583b8a9f
2026/12/07 11:23:26 INFO Confirmation PoC: initiating validation transition subsystem=PoC trigger_height=65136 exchange_end=65215 validation_starts_at=65220
2026/12/07 11:23:53 INFO Confirmation PoC validation starting subsystem=PoC trigger_height=65136 poc_seed_block_hash=aaa67b7d5b952940b65e32b587617a8ad4354330c56da7245a3a55a0dea22f2b

decentai@xj7-5:/srv/dai/gonka/deploy/join$ curl -s http://127.0.0.1:8000/chain-api/productscience/inference/inference/epoch_group_data/181 | jq -c &quot;[.epoch_group_data.validation_weights[] | {member_address, weight, confirmation_weight}]&quot;
[{&quot;member_address&quot;:&quot;gonka19j7at44zk0z5n4cefvafz4l2m0pj6k56gwu4qq&quot;,&quot;weight&quot;:&quot;3326&quot;,&quot;confirmation_weight&quot;:&quot;16634&quot;},{&quot;member_address&quot;:&quot;gonka1qclptfljwadfpfcmj3e294qvfe5red9g7ldn52&quot;,&quot;weight&quot;:&quot;3623&quot;,&quot;confirmation_weight&quot;:&quot;18117&quot;},{&quot;member_address&quot;:&quot;gonka1te7uryaf5vdyh4vwk9uqvt8spjq0atal3jsjhv&quot;,&quot;weight&quot;:&quot;3703&quot;,&quot;confirmation_weight&quot;:&quot;18519&quot;},{&quot;member_address&quot;:&quot;gonka1ty5ad9j2dp4x5p9a3e4rlq9sp2hknswpduzjer&quot;,&quot;weight&quot;:&quot;3515&quot;,&quot;confirmation_weight&quot;:&quot;17577&quot;},{&quot;member_address&quot;:&quot;gonka1ux0wfcw66rfnzgevkurhq6ln3j2dhzx34zq0u3&quot;,&quot;weight&quot;:&quot;3488&quot;,&quot;confirmation_weight&quot;:&quot;17442&quot;}]

decentai@xj7-5:/srv/dai/gonka/deploy/join$ curl -s http://xj7-5.s.filfox.io:19242/chain-rpc/validators | jq -c &quot;{block_height:.result.block_height, validators:[.result.validators[] | {pub_key:.pub_key.value, voting_power}]}&quot;
{&quot;block_height&quot;:&quot;65379&quot;,&quot;validators&quot;:[{&quot;pub_key&quot;:&quot;K8q3efPNiZiD3b3xQLXxKoSCjiJtZAt88fP8U7qwkVw=&quot;,&quot;voting_power&quot;:&quot;3703&quot;},{&quot;pub_key&quot;:&quot;UOG2fv7BiRjuQ8tMYAGIA7qd88zIg0ohl60Dy2jvDoQ=&quot;,&quot;voting_power&quot;:&quot;3623&quot;},{&quot;pub_key&quot;:&quot;Cjx8VtJcwD3bi/tFWWYByhkA0ywLCzBS3y1akFS01gY=&quot;,&quot;voting_power&quot;:&quot;3515&quot;},{&quot;pub_key&quot;:&quot;2p4KNPL481H6xuavebxh8zbzRAtm1b7s2Fr4xON+NBM=&quot;,&quot;voting_power&quot;:&quot;3488&quot;},{&quot;pub_key&quot;:&quot;miBGPmdDtnte3rKsEl56lxR+flM0XOUBKFBj1tO2h/8=&quot;,&quot;voting_power&quot;:&quot;3326&quot;}]}
</code></pre>

</details>

<p>Doc fixes: https://github.com/gonka-ai/gonka/pull/2398 — @maria-mitina, please review (I can't request reviewers from a fork).</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/maria-mitina">@maria-mitina</a></span>
    <span class="issues-meta-item">commented 2026-12-08 10:21 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian this is complete
we will need to update gonka-docs with new fee groups</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tcharchian">@tcharchian</a></span>
    <span class="issues-meta-item">commented 2026-12-11 02:50 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@maria-mitina do you mean this https://github.com/gonka-ai/gonka-docs/pull/1527 only?</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/maria-mitina">@maria-mitina</a></span>
    <span class="issues-meta-item">commented 2026-12-11 11:08 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian yes. the full list of groups (if it needs to be mentioned in Quickstart) will be availble after today's fixes to 2.17</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ismail-akh">@ismail-akh</a></span>
    <span class="issues-meta-item">commented 2026-12-12 01:52 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>Gonka wallet for the contributor reward: <code>gonka1r7le8nxnfppauu7ysxcnry8ycg69hvkdhp442p</code></p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2374](https://github.com/gonka-ai/gonka/issues/2374) every hour.
