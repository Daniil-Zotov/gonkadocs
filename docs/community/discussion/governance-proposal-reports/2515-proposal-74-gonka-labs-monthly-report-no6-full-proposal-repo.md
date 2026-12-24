---
title: "#2515 — Proposal #74: Gonka Labs - Monthly Report No.6 + Full Proposal Report"
source: https://github.com/gonka-ai/gonka/discussions/2515
discussion_number: 2515
category: governance-proposal-reports
synced_at: 2026-12-24T02:26:10Z
---

> 🔄 **Auto-sync:** from [Discussion #2515](https://github.com/gonka-ai/gonka/discussions/2515) every hour. 

# Proposal #74: Gonka Labs - Monthly Report No.6 + Full Proposal Report

**Автор:** [@gonkalabs](https://github.com/gonkalabs) · **Категория:** :bookmark_tabs: Governance Proposal Reports · **Создано:** 2026-12-19 18:32 UTC · **Обновлено:** 2026-12-21 13:31 UTC

---

## 📝 Описание


<img width="1920" height="1080" alt="fpsp" src="https://github.com/user-attachments/assets/ba4ce708-5564-407f-99c9-5ca531fa1be2" />


Hey! Gonka Labs here.

On June 12 the community passed [Proposal #74](https://gonka.gg/network/proposals/74). Six months of infra, ops, and products, through December 13. We posted a report each month. This one concludes the proposal window.

**Past Reports:** [July 18](https://github.com/gonka-ai/gonka/discussions/1477) · [August 18](https://github.com/gonka-ai/gonka/discussions/1612) · [September 19](https://github.com/gonka-ai/gonka/discussions/1815) · [October 19](https://github.com/gonka-ai/gonka/discussions/2059) · [November 21](https://github.com/gonka-ai/gonka/discussions/2304)

We are very gratefull the community decided to support the development of Gonka Labs products

Here is the December window (Nov 20 - Dec 19), product by product.

## Here is what we counted in the last proposal month:

- **Total Inference:** 1.149T AI tokens (59.0M finished requests).
- **Proxy:** 0.916T AI tokens.
- **OpenBroker**: 0.233T AI tokens.
- **rpc.gonka.gg:** 104.3M gateway requests.

## What shipped

**proxy.gonka.gg**

- Status page rebuilt around tokens: throughput, incoming against served, and the rate per second, per minute, per hour, in total and per model. Throughput is served tokens over 6 hours.
- Dark theme live on Nov 22. Light is still the default.
- Gateway containers updated according to the latest releases, changes and network stack modified to allow better throughput.
- Multiple containers brought up to allow more concurrent traffic.
- Automatic host monitoring and better quarantine process rolled out.
- A public page with an expired saved login now stays on that page instead of bouncing to authentication.

**OpenBroker**

- The requests view upgraded to load faster with bigger data in the query ranges.
- Per-model and global cap unified with rolling limitter and automatic limit adjustement.
- Deposit system upgraded - everything that landed on chain but was never credited was credited.
- Brokers: 308 registered, 117 active.

**gonka.gg**

- MCP endpoint with 41 tools (public set without a key, full set with one, 500k requests per UTC day).
- A proposal-executed purchases restored on addresses that used endblock distributions. 
- Live parser now keeps new endblock proposal executions from block 7,213,805 forward.

**rpc.gonka.gg**

- Dec 8: one Feather upstream stalled for about five hours. Traffic stayed on live nodes, it took v0.2.16-post5 (CosmWasm DoS fix plus CometBFT/SDK hardening) and caught up.
- Index now: 120.8M transactions, 1.96B hardware snapshots across 38,538 hardware nodes, 399,025 epoch-performance rows, 6,253 slashing events. Transaction count barely moved since Nov 20. Hardware snapshots went from 1B to 1.96B.

**Pulse**

- Parser logic tightened so collectors are stricter about odd posts.
- Eviction policy upgraded so old odd posts are ejected

**gonkalabs.com**

- Reports are added to articles list.
- Playground refactored. Better CosmWasm parsing and faster contract build time.

### Existed on June 12 vs launched in the window

**Already live on June 12:**

| Product | What it is |
|---|---|
| proxy.gonka.gg | OpenAI-compatible inference API |
| gonka.gg | Gonka chain explorer, tracker and inference dashboard. |
| rpc.gonka.gg | public RPC / LCD gateway |
| G-Meter | public broker probes |
| GG Wallet | Chrome Extension wallet |
| OpenGNK, GNS, Contract Playground | Names service layer for the chain and contract playground |
| gonkalabs.com | the index in front of the products |
| gonkavote.com | Opensource pre-voting layer for gonka.ai proposals (https://github.com/gonkalabs/prevote) |
| [GonkaPay](https://github.com/gonkalabs/gonkapay) | Opensource payment gateway for Gonka token and WGNK - public repo created June 11, one day before the vote |
| [feather](https://github.com/gonkalabs/feather) | RPC node software behind rpc.gonka.gg |
| [rpc-pooler](https://github.com/gonkalabs/rpc-pooler) | RPC pooling used in the gonka.gg infrastructure |
| [tx-scanner](https://github.com/gonkalabs/tx-scanner) | Transaction index behind the gonka.gg explorer |
| [wasm-cloud-compiler](https://github.com/gonkalabs/wasm-cloud-compiler) | Smart contract compiler service for the Contract Playground |
| [gonka-agent](https://github.com/gonkalabs/gonka-agent) | Gonka agent tooling |
| [gonkaclaw](https://github.com/gonkalabs/gonkaclaw) | Script that installs openclaw and connects it to gonka.ai |
| [keplr-chain-registry](https://github.com/gonkalabs/keplr-chain-registry) | Keplr chain integration for Gonka |

**Launched between June 12 and December 19:**

| Product | Launched |
|---|---|
| [OpenBroker](https://openbroker.gonka.gg/) | June 23 |
| [Pulse](https://pulse.gonka.gg/) | July |
| [PTD](https://ptd.gonka.gg/) | July 31 |
| [Workspaces](https://proxy.gonka.gg/workspaces) | August |
| [Gonka Chat](https://chat.gonka.gg/) | September 3 |
| [x402](https://x402.gonka.gg/) | September 3 |
| Share&Earn | October 13 |
| [gonka-chat](https://github.com/gonkalabs/gonka-chat) | September 1 - open-source repo for Chat's encrypted inbox |
| [x402-gonka](https://github.com/gonkalabs/x402-gonka) | September 2 - open-source repo for the x402 facilitator |


## Proxy.gonka.gg

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/lQlr0l6d0Jbrz86.png)

Our own Gonka inference broker hit new records month after month

proxy.gonka.gg, 12 June–19 December 2026 (UTC). 

**Tokens and requests:**

| Month     |        Requests | Tokens in |  Tokens out |
| --------- | --------------: | --------: | ----------: |
| Jun 12–30 |       8,874,311 |    18.74B |       4.73B |
| July      |      32,123,681 |    69.21B |      17.69B |
| August    |      32,201,527 |   128.40B |      10.95B |
| September |      76,946,680 |   328.39B |      15.84B |
| October   |      95,396,799 |   744.68B |      26.55B |
| November  |     122,689,286 |   881.32B |      39.14B |
| Dec 1–19  |      86,911,432 |   633.85B |      41.43B |
| **Total** | **455,143,716** | **2.80T** | **156.34B** |



**Monthly Active User**

Over the last half a year, Proxy showed a significant traction. While some users became stale and inactive, the other part remained active. Over the last 30 days, there are **20 811** active users



**What shipped on the proxy over the period:**

The API moved off the old shared host onto its own machine, with its own database and its own DevShard gateway. Customers got keys, balances, usage history, and a public status page that does not show host addresses. Serving followed the network: DevShards v3, then v4.1, v4.2, then v6 in the week of 17 November. The public URL and the keys did not change. A second gateway was added and traffic was split across the two. /status shows the combined pool.

The lineup became MiniMax M2.7, DeepSeek V4 Flash, and GLM 5.3 Flash. Kimi K2.6 was removed once the network stopped serving it. Context on the live list is 180,000 for MiniMax and 400,000 for DeepSeek and GLM.

Workspaces shipped with chat, documents, slides, and sheets. Chat gained MCP, web search, deep research, and file reading. New accounts get web search, deep research, and image attachments from the first request. File reading stays free inside the published limits. A docs wiki went up in English and Russian. OAuth and partner accounts were added. Top-ups take crypto, GNK, and WGNK. GNK and WGNK buy twice the tokens of other crypto.

A full model no longer fails the call immediately. The request waits for a slot. If the wait runs out, the error names the full model and a model that still has room. A chat reply that the client disconnects from keeps running, and the finished text is there when the thread is opened again. A completion carries the same cost the dashboard will show.

In December the status page was rebuilt around tokens: throughput, incoming against served, and the current rate per second, per minute, and per hour, in total and per model. A public page with an expired saved login stays on that page. A GLM host whose context was far below the advertised window was removed from rotation after it rejected normal client requests.

Proxy.gonka.gg remains leading Broker by request and token count, and stands as one of the most wide-used brokers in the network.

## OpenBroker

[Launch note, June 23](https://github.com/gonka-ai/gonka/discussions/1363). [openbroker.gonka.gg](https://openbroker.gonka.gg) · [api.openbroker.gonka.gg/v1](https://api.openbroker.gonka.gg/v1) · [stats](https://openbroker.gonka.gg/stats) · [status](https://openbroker.gonka.gg/status) · [docs](https://openbroker.gonka.gg/docs)

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/CLWgGBl5LDYg6ja.png)

Managed DevShards. Register, deposit GNK, take an `obk-` key, point any OpenAI client at the API. No wallet whitelist, no escrow rotation of your own. GNK billing, no markup on the inference itself. Updates also go to [t.me/openbroker_gg](https://t.me/openbroker_gg).

OpenBroker's registry, which is the part a person can count without a token query:

|        | Registered | Active |
| ------ | ---------: | -----: |
| Jul 18 |         48 |     33 |
| Aug 18 |         70 |     52 |
| Sep 18 |        142 |     77 |
| Oct 18 |        175 |     96 |
| Dec 19 |        311 |    117 |

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/609iIjx5pfCf3WK.png)

*https://openbroker.gonka.gg/stats*

**June and July.** Launched June 23. By July 18 it was already the path a set of public relays were pointing at: lots of public brokers, and a handful of private accounts. Production left the early Railway box (itself a move after the Qupra trouble at the end of June) for a dedicated server. Same public domains.

DevShards v3 went on both production gateways ahead of the network deadline. 50/50 sticky split behind the router. The cutover was one gateway at a time: drain, switch, check MiniMax, then the other. Classic `/v1/devshard` was going away. Brokers did not have to notice.

The cabinet grew per-request usage, with the participant and the redundancy attempts, and a cost reconciliation. `GET /v1/usage` and `GET /v1/usage/{id}` so an integrator can see whether a request settled, what tokens and cost we recorded, and the FinalCost snapshot when the gateway returns one, without scraping the page. A fixed overhead of about ten seconds on a call was the escrow path and block time. A band of large prompts that hung was treated as a gateway and host problem and fed back while production traffic kept moving.

**August.** DeepSeek-V4-Flash minted on both gateways, live August 14. Docs, status, and the canonical model list followed. The escrow maintainer refills MiniMax, Kimi, and DeepSeek to a per-model target, on each gateway on its own. Hard caps on opens per run and opens per day, and a floor on the operator wallet, so a refill cannot drain the operator dry. DeepSeek clients get `reasoning` and `reasoning_content`, so a contract client sees the thinking fields. The deposit screen says the address is custodial, with the steps written out. Password reset landed. Proxy's own fallback, the secondary accounts, kept using OpenBroker as the overflow path. That is the 0.115T inside the Proxy number later.

**September.** Serving moved to `/devshard/v4.1`. Same URL. Keys stayed. GLM-5.3-Flash came on (`zai-org/GLM-5.3-Flash`). Public `/status` shipped: incoming versus served, errors by model and by reason, in-flight against the cap, shard counts. No host IPs, no escrow ids. Incoming is a thin line, so an over-capacity band does not paint the chart red. A confirmation-PoC dip is labeled as hosts leaving inference. Concurrency and token caps went up. Escrow targets moved with them: DeepSeek 22 to 40, GLM 12 to 24, MiniMax stayed at 40. DeepSeek had been sitting on our own ceiling, not on empty network weight. The gateway scales itself down if the target gets greedy, so we stopped there.

Register stopped jumping to the OTP step with a password under 8 characters. The API already rejected it. The form had been sending the email anyway. The cabinet got a desktop and phone pass. Billing started showing the network cost of opening the escrows we raise for traffic, as an Epoch escrow line, split by your share of successful tokens that epoch. If an escrow settles, the remainder is not billed. Inference stayed no-markup. The cabinet stopped hiding the network fees next to it.

**October.** Both gateways moved to `/devshard/v4.2`. v4.1.3 came off. Same URL, no key rotation. Kimi left the lineup. The public list became MiniMax-M2.7, DeepSeek-V4-Flash, and GLM-5.3-Flash, and it is still that list. Docs, `/v1/models`, and `/status` match it.

`/status` started reading capacity as a share of epoch host weight. The effective cap is that share times the configured max, so a card can show a small cap while the escrow counts are full. "Unavailable" is weight we are not using. "Quarantined" stays at 0 while quarantine is in shadow, so those are not the same list. Each model row is in-flight against its own live cap. A red capacity number is hosts.

A host that fails used to sit out for 30 to 60 minutes. That window is now mostly seconds: an empty stream and a stalled winner at a few seconds, HTTP and transport failures a bit longer. One bad stretch no longer parks a heavy host for the rest of the hour. The cap on `/status` still moves when several large hosts drop at once. It comes back when they do.

The cabinet got 24h / 7d / 30d / all, pages, and duration. Model logos match the proxy. Our secondary broker fallback is labeled as the proxy.gonka.gg fallback. The cabinet itself moved onto the same design system as the rest of our services.

**November.** v6, the week of November 17, after gonka.gg could see the new route. Same public URL.

The cabinet follows the explorer. A request opens the exact inference: `https://gonka.gg/network/devshards/escrow/<escrow>/<inference>`. An escrow id opens the escrow. A GNK ledger row opens the transaction. Gateway rows link out as well. Duration is in seconds, with milliseconds under that in a smaller face. The tokens column is the total on the first line and input / output under it. Counts stay full: 11,080 is 11,080. The time window on a widget stays on the range you picked. It had been snapping back to a shorter range after a refresh.

The requests view was stalling on large accounts. Recent requests hung. `/api/auth/me` took more than ten seconds and then timed out, which made the whole dashboard look down. The page now loads much faster. A deposit that had landed on chain and had not been credited was credited, on the same watcher. The active tab is marked. Top-up sits where a broker who has paid before can find it.

A prompt that cannot fit the model, leaving room for the completion, is refused before it is sent. The estimate is local. It uses the tokenizer for that model family. The target is the model's context minus a completion reserve, on the order of 16k tokens, so a prompt that would finish a few tokens over the limit is caught with the output still possible. The check is per key. A key that keeps sending those prompts is backed off, and the error says why and for how long. A later normal-sized prompt clears it. One oversized call does not reject every other call on that account. A broker who only rides OpenBroker and a broker running their own book get the same rule. The failure used to show up as a host error, an escrow hold, and a red row on `/status`. Hosts had been seeing callers send well past the context window, on the order of a million tokens, which pins an escrow until someone clears it by hand.

GLM was returning 429 with `openbroker_cap` while the model card still showed room. There were two caps. Each model had its own, and a single shared cap sat underneath them. MiniMax alone, across the two gateways, was already near that shared number, so GLM had almost nothing left and the card, which reads the model cap, looked fine. The shared cap now sits above the sum of the model caps and it can never happen again.

## Pulse

[pulse.gonka.gg](https://pulse.gonka.gg)

This was the first slice of the transparency item in the proposal. The text called it MTD. Public Gonka coverage in one place, tone scored by Gonka inference through the proxy, next to GNK market data. Anyone can see what the ecosystem is saying without opening ten tabs.

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/tZYgVdXO1c3d8RI.png)

**July 18.** Full app: API, web, Postgres, collectors on about a two-hour cadence. Sources were X, Instagram, YouTube, and a curated web and press list. The board: last-24h activity, reach, and engagement, a sentiment gauge, a 14-day tone chart, GNK from Uniswap v3 plus HEX, market Fear & Greed, top creators, the feed, English and Russian. Sentiment runs on the network, through proxy.gonka.gg. Embedded on the gonka.gg homepage (sentiment, Fear & Greed, latest news, a link out). Public read API for stats, market, feed, news, and creators. Other dashboards were already taking it next to basic network info.

About **2,600** posts, **11.9M** reach, **149k** engagement. Every indexed item scored. The daily reading was in the mid-50s, neutral. Last 24 hours, which moves around: about **43** posts, **784k** reach, **4.5k** engagement.

**August 18.** **3,000+** posts, **11.4M+** reach, **129k+** engagement. Sentiment still 100% scored, reading about 65. Reddit and TikTok collectors. A noise filter and a Top Creators filter so a homonym does not own the board, including an off-topic X "gonka" filter and a UTF-16 emoji cleanup in ingest. TikTok Top Creators stopped letting junk accounts dominate. Telegram community pulse, plus a discourse digest in English and Russian, with sentiment chips and topic bars. More press: curated sources, Medium, original-article discovery. Mobile and feed QA, creator profile links, a fallback when the GNK price archive misses.

**September 19.** **4,348** posts, **28.4M** reach, **232k** engagement. Sentiment reading **75**. Last 24 hours: **22** posts, about **491k** reach, **414** engagement. Sources unchanged from August, plus Telegram and discourse on the side.

The chart units say posts, views, engagements. A bare 13.2k was being read as whichever of those the person hoped. The sentiment chart says index. The gauge got faces on the ends, because it was being read as the market Fear & Greed widget sitting next to it. The "N items analyzed" line under the gauge was just repeating the hero count, so it went. Top Creators had been overweight one viral clip. If a collector misses a few days, the catch-up updates stored counts. It does not dump the gap onto today's bar anymore.

**November.** Two more web sources. The community portal's weekly editions, dated by the edition week: the collector picked up **18** of them, the latest in the feed at the time being the October 24 roundup. gonka.ai's network-updates page: **133** dated posts, including the October 17 note on wider PoC coefficient ranges. In the news list they sit with the other official digests, a couple at a time, so independent articles still lead the page.

Pictures scale to the card width and keep their own height. The full frame stays visible. YouTube thumbnails were being sliced to a tall crop, which cut the title burned into the preview. A wide preview stays wide. A square one stays square.

**December.** We updated parsers logic, making collectors stricter to mitigate ability to parse odd posts.

## Workspaces

**Docs**: https://proxy.gonka.gg/docs/workspaces

**August**. A product on the proxy account, not a separate bill and not a separate company. Chat, Docs, Slides, Sheets. The agent writes them in one session on Gonka inference. Pick a surface and share the finished space.

In chat you can attach images, PDF, text, HTML, XML, CSV, XLSX. File ingestion, if the account has it on, sends the model the contents. Inside Workspaces that stayed free from the start. September made file ingest. Inference is still the network rate.

MCP showed up in chat in August, then on the API in September. Opt-in. `/v1/chat/completions` can list and run remote HTTPS tools and return the final answer. Local npx and stdio stay in the client.

**September** also shipped shareable Workspace URLs.

**October**. Deep research runs from the Workspace composer on the same loop as Chat and the API. The research board replaces the generic "Thinking" line. Text already written is kept if you close the page mid-stream. The extra title row is gone. Share sits on the chat row. The model picker follows `/v1/models`. Kimi is not offered. A failed inference turn retries on its own, three tries, then one error. Stop, and an empty balance, are not retried.

Interactive answers landed in Chat and Workspaces the same month. When a chart or a calculator is more useful than a paragraph, the model emits one or two fenced `gonka-ui` blocks and the page draws them. A line, bar, area, or pie chart. A small dashboard. A diagram you can click through. A slider. A short frame-by-frame motion. Choice buttons, which fill the composer and do not send by themselves. Nothing in the block runs as HTML or JavaScript. A plain factual answer stays text. "Build me a tracker" is still a Workspace, not a widget in the thread. A normal API client still just gets the text. Docs: [proxy.gonka.gg/docs/chat](https://proxy.gonka.gg/docs/chat).

## PTD

[ptd.gonka.gg](https://ptd.gonka.gg) · [the reports](https://ptd.gonka.gg/reports) · [this proposal](https://ptd.gonka.gg/reports/74)

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/sXoCHFxhE1jeo7o.png)

The proposal asked for a marketing transparency dashboard. Pulse was the media half. PTD is the governance half. We shipped it under this name. There is no second MTD app.

Every passed on-chain proposal is listed. A team can claim a page, with a contact and a moderator review, and then post tasks, updates, and discussion. Core-team GitHub reports are ingested for claimed and unclaimed proposals. You can read everything without an account.

Built late July. Email and GG Wallet auth, proposals cached from rpc.gonka.gg, claim, tasks, append-only updates, discussion. TLS on July 31.

Early August: on-chain tasks on the claim form, the full proposal text on the page (the claimant can edit it), claims through a moderation queue, images in the editor. August 6 we started ingesting the Core team's Governance Proposal Reports. Public `/reports/[id]`, no auth, no claim wall. Home shows the latest five, with a preview and an excerpt, plus the grid. August 13, a proper card when someone pastes a PTD link into Telegram.

September: Report No.2 hosted on PTD itself, August 19, at `/reports/74`. GitHub still has the thread. PTD is the copy you can share if you only want the dashboard. A proposal page used to show one ingested thread. It lists every report for that id, newest first. Cards jump to the right report. Bodies can start with a screenshot and still parse as markdown. The first time we posted Report No.2 that way, headings and links printed as raw `**` and `##`. Fixed the same day. As of September 19 the public list also had reports for proposals 82, 77, and 51, plus both of the #74 notes.

This page, if you opened it on PTD, is that stack. Five monthly notes on proposal 74, plus the other public reports the ingest picks up.

## Gonka Chat

[Launch note, September 3](https://github.com/gonka-ai/gonka/discussions/1711). [chat.gonka.gg](https://chat.gonka.gg)

A mailbox for a Gonka wallet. GG Wallet or Keplr. You write a `gonka1` address or a `.gnk` name. Identity is the address. A name is optional. No gas. Messages and files encrypt in the browser before they leave. If the other side has not opened Chat yet, they can still read it after they sign in.

What was live by mid-September, built from late August: direct chats, groups, and channels (a handle like `@squad`). Files, replies, mentions of a person or the whole room. An invite does not dump you into the room. Add-to-room creates an invite. The room shows up when you hit Join. Open invites sit in Incoming. Push got less flaky. A pass on the open-chat window, the new-chat flow, and the phone layout. A first-run note. A Labs system note in the inbox is read-only, so it does not look like a DM you can answer. gonka.gg wallet pages got a Message button and an unread badge off `GET /api/<address>/count`.

October put the same mailbox inside GG Wallet 0.2.1. Encryption is on the device, the same nacl room key the website uses, then only ciphertext is uploaded. Signing in is two wallet signatures and does not spend GNK. The encryption signature is over the fixed string `Gonka Chat encryption key v1`, so the inbox matches the one in the browser. Switch wallets and the inbox follows that address. Keys stay stored per address. Filters: All, DM, Group, Channel, Inbox. Each row has a type and how long ago the last message arrived. Your messages show Delivered until the other side opens them, then Read. In a group, Read by the people who opened it. Channels do not track reads. In a group or a channel, @ mentions the other members. Tap the title to see who is in the room and their role. A `.gnk` name in New message resolves to the `gonka1` address as you type. An unknown name cannot be sent. The home-screen Chat button shows the unread count for the active wallet. The same count sits on the browser toolbar icon and refreshes about once a minute. Blank when there is nothing. 99+ when the mailbox caps the total.

## x402

[Launch note, September 3](https://github.com/gonka-ai/gonka/discussions/1710). [x402.gonka.gg](https://x402.gonka.gg) · [github.com/gonkalabs/x402-gonka](https://github.com/gonkalabs/x402-gonka)

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/UXP7cDcxiYh1iZ1.png)

An agent hits a URL, gets 402, pays in the same request, gets the resource. No signup, no API key, no checkout. Coinbase started the standard. The x402 Foundation under the Linux Foundation runs it. Gonka did not have the rail. We shipped a public facilitator so the same flow works here, in native GNK or Ethereum-bridged Circle USDC.

"Agents settle on Gonka" means they can pay a product that accepts GNK or USDC here. The agent is a program. It is not hosted on the chain.

What shipped, late August through early September:

- Public facilitator: `/supported`, `/verify`, `/settle`, `/discovery/resources`, a paid `/demo`
- Docs on the same host, English, Russian, and Chinese: get started, sellers, CLI, protocol, HTTP API
- A CLI in the repo: `pay` (sign locally, retry with `PAYMENT-SIGNATURE`), `keygen`, `serve`
- GNK is `ngonka`, 9 decimals, a `MsgSend`. Bridged USDC is the CW-20, 6 decimals, a contract transfer
- x402 v2, network `cosmos:gonka-mainnet`, scheme `exact`, transfer `signed-tx`, flow upfront
- Open source on September 3. `git clone` and `go run`

The client hits a paid URL. The server answers 402 with the network, the asset, the amount, and `payTo`. The client signs a Gonka transfer and retries with the payment header. The seller calls `POST /settle` here. The transaction goes on chain. Then the resource is served, with a `PAYMENT-RESPONSE` and the hash. Settlement is upfront. Money moves first. The client signs the full transaction. We broadcast it. We do not hold the funds. A seller does not talk to the chain. Return 402 with what you accept, then settle on x402.gonka.gg after the client retries. Same hook for a shop, another agent, or a broker that wants agents to buy from it.

## Share&Earn

October 13. [proxy.gonka.gg/earn](https://proxy.gonka.gg/earn).

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/EbnvL7sKKEc9O3L.jpg)

500B AI tokens, set aside as 1,000 rewards of 500M each, for people who show Proxy being used in public. A screen recording of a real workflow. A tutorial. A writeup with a number in it ("saved X hours", "cut the process by Y%"). A public project or a template built on Gonka. A generated video is fine if it actually says something about using Gonka. A screenshot of the homepage is not the brief. A bare mention is not enough.

Publish it (X, LinkedIn, YouTube, Instagram, Reddit, a blog, a forum) and send the link through the form. We review it and credit 500M tokens to the account. One account, one bonus. Empty accounts, inflated views, and posts that never mention proxy.gonka.gg do not qualify. The pool is finite. Share&Earn is ended now.

## gonka.gg

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/0UTxpnsfbnE81B5.png)

The proposal called this V2: a faster engine, honest GPU and inference numbers, usable on a phone. It was already the explorer on June 12. The six months are what changed on it.

**July.** An external QA pass, desktop and mobile, on the order of **240** bugs closed. The desktop tracker was into the 170s, mobile into the 60s, and it stayed open because new features kept landing in it. The pile was the unglamorous one: mobile layouts, charts and maps and tooltips leaving the screen on touch, tables and cards, status badges, filters, missing translations, reward and weight tooltips, incomplete-epoch edges, block and transaction and wallet polish. We wrote at the time that this was the difference between a site that works for some people and a site that works for most of the people already on it from a phone, on the order of 10k a day on the inference page.

The chain had stopped emitting a transaction per inference. We stood up a devshard poller into ClickHouse, aligned with the v3 flow. v2 and v3 both get probed, and the live shard lists are unioned, so a gateway switch does not silently zero a host. The load that ingest put on the network dropped hard. The July note wrote it as about 28k less, and in the longer paragraph as on the order of 27k. `/network/inference` is that pipeline: 24-hour stats, gateway traffic, timelines. Model Weight Share on `/network`, per epoch and across epochs, cached so it stays fast. GPU and reward-per-weight charts behave on an epoch that is still open. Holder rows get pruned when a wallet falls under the threshold, so a ranking does not keep a wallet that no longer qualifies. Supply has a fallback when an LCD flakes. The frontend, an API that scales out, and the archive (ClickHouse, the transaction scanner, the poller) sit so a frontend fix does not take indexing down.

**August.** Holders got an account bubble map, a holders chart, and new/active account series. Account totals are cumulative. Dust transfers still count in the total, and they stopped inventing a pile of "new accounts" on their own. Inference got Confirmed versus All on 24-hour gateway traffic, and a 24-hour per-model token table. Public DevShard aggregates on the API, so a partner does not have to scrape the HTML. A new broker showed up in the gateway panel. The inference map's live arcs came back, and multi-broker traffic on it was made fair.

Numbers that were wrong got corrected. Live Devshard Flow had a participant cap stuck at 12. Uncapped. Stale ghost ML nodes were inflating GPU counts. Model Weight Share was counting confirmation weight. It recounts hosted PoC. The reward calculator was showing 0% GPU weight coverage. Proposal 95 was showing 3 voters where the chain had 12. Escrow inferences were duplicating on a nonce-versus-id mixup. Readable transaction-type labels, copy toasts, an epoch countdown in the header, market cap and FDV on the ticker, supply and account rows back in the price tooltip. The assistant, which was already there, got a reliability pass on live data. Full Chinese. Wallet pages got account details and a transaction summary. On a phone: homepage blocks, the header, the blocks and rewards widget. The GPU page defaults to the top 4 plus a latest-epoch mix, instead of 12 overlapping lines. The inference tab stopped overflowing the viewport.

**September.** AI Tokens on the homepage. Click it: Confirmed or All, 10 / 30 / 90 days or everything, jump to inference. Confirmed is billed in plus out after finish. All adds claimed prompt on Gonka Labs requests that are accepted and not finished. Other brokers' unfinished probes stay out of All. Participants expand to this epoch's ML nodes, including a host that added a card after confirmation. The DevShard columns have an explainer: Total, Missed, Valid, Invalid, and Miss% are the whole epoch. Missed = 0 means we counted zero timeouts that name that participant. Most timeouts never name an executor, so they do not land on a row.

Featured proposals on the homepage render. The proposal list updates when a new one is on chain, served from cache so a slow chain read cannot blank the page. Pages after the first show turnout and quorum. Wallet heatmap: click a day, see that day's transactions. IBC holders grouped so one wallet is not five junk rows. [gonka.gg/snap](https://gonka.gg/snap) for the MetaMask snap. A shared transaction link carries a summary instead of a blank title.

**October.** Gateway v5 (`/devshard/v5`) counted next to v4.1, v4, and the older mounts, so that traffic shows on the inference tab. Image tags 4.1.1, 4.1.2, and 4.1.3 are not their own routes. Hosts serve them on `/devshard/v4.1`, and they were already counted.

Two charts moved onto the inference tab, between the 24-hour cards and gateway traffic. One is quality: finished and accepted against missed and invalid. It can lay AI-token volume on the same line. The other is average request size. Names and tooltips match what the chart is.

PoC fee readiness is a tab on participants, [gonka.gg/network/participants?view=fees](https://gonka.gg/network/participants?view=fees), with the same wallet avatars as the rest of that page. After v0.2.16, store-commit and hardware diff need a fee. The tab shows whether the warm key's fee grant can still pay it. A grant is often 10 GNK. When it is spent, the warm key stops.

H100 equivalent stopped flashing 0 in confirmation PoC, when the epoch has no fresh H100 80GB HBM3 sample. The card holds the last good weight-per-card. The tooltip says the sample is weight per GPU. The v0.2.16 sample counts H100 80GB HBM3 nodes on mixed hosts. A host is no longer dropped because another card in the box is not an H100. The same median fix covers other cards, including an RTX 5090 that the old rule was dropping. Delegations hold their shape on refresh. One chain read is served until the next refresh.

Chart modals (weight, H100, participants, AI tokens) track the point under the cursor, zoom on scroll, and pan by drag. Double-click resets the window. A transfer row on the homepage opens the transaction. Amounts are no longer forced to three decimals. 0.0098 GNK stays 0.0098 GNK in the list and on the transaction page. Market cap is native circulating supply times the HEX price.

Proposals translate to English, Russian, and Chinese when they are discovered, and the page follows the language you already picked. The translation is prepared ahead of time. It does not run while the page loads.

The balance on a wallet page is a live chain read, in milliseconds, not a cached number. The balance chart starts at that live balance and walks every transaction backward, so the line cannot go negative. Days, hours, or minutes. Neighbors: the transactions with one counterparty, in a modal, instead of hunting the full history.

The embed, one key, for other sites. Apply for a key, then call it from the browser:

- `GET /api/embed/v1` lists the datasets
- `GET /api/embed/v1/charts/network` is the four homepage sparklines: weight, H100 equivalent, participants, AI tokens
- `GET /api/embed/v1/network` is confirmed tokens for the last closed epoch and the last 24 hours, the WGNK price (HEX mid), and the models hosts are serving
- `GET /api/embed/v1/usage` is the live usage cards: inferences and tokens in the last closed epoch, the hosts that served them, and the live model ids

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/Iu6ragpeVAwOGdx.png)

Confirmed tokens on that route are billed input plus output after a request finishes. Same rule as the inference page. gonka.ai reads this. In December the H100 figure on their site and ours had drifted (1,223 against 1,533) and the snapshot label was stuck on November 26. Their pull request merged December 4. The embed key was left as it was. We have not rechecked whether the two sites match today.

**November.** The restyle went to production from October 22 through November 2. It covers the surfaces people actually use. Inference and the devshard tab. The homepage, including the chart modals and the top bar. Proposals, and a single proposal. Participants. Transactions and blocks. A transaction, including the grouped detail so a section reads as one card. Delegations. GPUs. Token holders. The community fund. Slashing. The tools menu: reward calculator, faucet, names, node tracking. The assistant. An address. An escrow. A single inference inside an escrow.

GPU charts drop the row of pills. Selection is a control, "N GPUs", with a settings icon and a tooltip on "current epoch" and "top 4". The first visit to `/network/gpus` explains that once. Charts on the homepage and on the GPU page zoom on scroll and pan by dragging. A drag that changes the scale animates. Double-click resets, the same gesture as the October modals. The escrow page draws store, commit, inference, validation, and settle as a sequence, with a tooltip on each step for what it is and when it happens. Amounts on transfer rows read the way other explorers do. 150 GNK is 150. A fractional amount keeps the places it needs. October stopped forcing three decimal places. This pass stopped painting `.00` onto a round amount. The faucet page fits the screen width. The search field no longer renders black type on a black fill. Names and the faucet keep the content width they were given, and both stay centered.

On November 13 the index stopped undercounting when the devshard URL moved. The poller reads older mounts and newer ones, so `/devshard/v6` lands in the table without a manual route. Proxy and OpenBroker moved onto v6 the week of November 17, after the index could see it, and that traffic is in the series. GLM is on the devshard tab. A model the chain was serving and the tab was not listing is listed. Double-counted model names on the inference tab were fixed. Chain reads for the explorer go to rpc.gonka.gg. A direct poll of host LCD endpoints every few seconds was load those hosts should not carry, and it was not buying fresher pages. Health checks against hosts are once a minute. The indexer addresses are allowlisted on the RPC, so that traffic is served and is not scored as abuse.

An address can filter the history, sort it, and split incoming from outgoing. The controls sit behind the settings icon, so the default view stays the list. The query is the one the page already used. It is fast on an address with a long history. The page size on that read is 500,000, which is what a full export needs. Bridged balances sit on the address. WGNK and the other bank denoms, a row each, the amount, and the history that belongs to that denom. A wrapped transfer from Ethereum that never showed next to native GNK is in that history. Opening the address and seeing only GNK was hiding the bridge. Neighbors, from October, are unchanged.

The homepage weight card can show H100 equivalent or the physical GPU count. The H100 figure keeps the October rule. The embed grew the same month: 24-hour model usage (the block on `/network/inference`), the proposal list and a single proposal (turnout and the translated body, `en` / `ru` / `zh`), and the sparkline as H100 equivalent or as the physical GPU count. Proposal pages still update when a new proposal is on chain. The translation is still prepared ahead of time.

**December.** A purchase executed by a passed proposal was missing on the address. The indexer had kept the 500 GNK deposit refund and dropped the two legs that mattered. Those legs are on the address now. The live parser keeps new endblock proposal executionsю

The explorer speaks MCP. [gonka.gg/api/mcp](https://gonka.gg/api/mcp), spec at [gonka.gg/api/mcp/docs](https://gonka.gg/api/mcp/docs), browser docs at [gonka.gg/api/docs](https://gonka.gg/api/docs). **41** tools: balances, transactions (including internals, token transfers, receipt, status), blocks, token supply and holders and info, contracts and creation, logs, address labels and funded-by, names, chain info, gas, participants and rewards, inference summary, top models, gateways, the community pool, slashing, delegations, a network snapshot, model usage, proposals, and search. No key gets the public set. A key from [gonka.gg/public-api/auth](https://gonka.gg/public-api/auth) unlocks the rest, 500,000 requests per UTC day. An embed key the partner sites already hold still works, and it does not spend that daily quota. The account tab is [gonka.gg/public-api/account](https://gonka.gg/public-api/account).

## rpc.gonka.gg

[rpc.gonka.gg](https://rpc.gonka.gg) · [endpoints](https://rpc.gonka.gg/endpoints) · [health](https://rpc.gonka.gg/health) · gRPC `rpc.gonka.gg:9090`

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/osjQ3IacZrZ3d4l.png)

Already the public RPC on June 12. The free pool, Hyperfusion and 6block, JSON-RPC failover, CosmWasm limits, and IP scrubbing were in place before the first monthly note. Wallets and the explorer only look healthy if this stays on tip. Point at `https://rpc.gonka.gg`. Chain JSON-RPC, Cosmos REST, transaction lookup, the block feed, address history, slashing, the hardware registry, and epoch performance sit behind that one host.

**August.** gRPC on port 9090, TLS at the edge, Feather nodes behind it. Weight and drain when a Feather is in recovery after an upgrade. The live gateway moved to a new host. API keys and users came with it. Keplr and GG Wallet kept working. Archive ClickHouse and the transaction index followed the indexer box. Some pool nodes lagged in late July. We drained them, rerouted, and brought them back when they caught up. One Feather was decommissioned. The pool still served, on a faster box. `/health` no longer hangs because one sub-service is dead. Probes are time-bounded, so a dead scanner cannot freeze `/health` or the "Powered by" strip. Full mobile layout.

**September.** The wallets broke because of main code update from the protocol side, then the path they actually use got fixed. GG Wallet, Keplr, and CosmJS POST JSON-RPC (`status`, `abci_query`) to `/chain-rpc/`, which is a different pool from the GET Feather path. One community backend started returning 503. The gateway forwarded the first 503 and never tried the next node. Balances went blank even though other backends were fine. The pool now walks every backend on 502, 503, and 504 before it fails. `broadcast_tx` 500 is not retried. We do not want a double submit. Health checks for that pool look at the real JSON-RPC status path, not a webpage that is always 200. A second phone pass on the landing and health pages: hero buttons, the "how traffic flows" stack, the Powered-by cards. As of September 19, `/health` showed 5 backends up, 2 Feather plus community.

**October.** The public counter starts September 24. Through October 18, **84.1M** gateway requests in 25 days. Peak day about **3.84M** on October 5. Last 7 days about **23.7M**. About 40 requests a second through the day. The homepage was near 44 req/s at the close of October 18. September 19–23 is not in the series. The chart says "not recorded" for anything before the counter existed. That count is gateway traffic, including anonymous calls. It does not include the public pages. The homepage is a live rate, the last 60 minutes, and requests per day with a 7 / 30 day switch. Hover a bar for the count.

Accounts closed. Report No.3 still had an optional `/access` key if you wanted usage tracking. Login, sign-up, portal keys, and checkout return 410. `/portal` sends you to `/access`, and that page says the same thing: no account, no API key, no rate limit. The public charts replaced per-key usage. The site was restyled to the same system as the proxy and OpenBroker.

A historical transaction lookup that was stuck on a 503 now fails over. A tx-by-hash GET on `/chain-api` was nginx 503. `/chain-api` only went to the two Feather nodes. One node's chain API was down. The other answered, then rejected the height: the transaction is in block 6,330,721, and Feather's earliest kept block was about 6,474,695. Other community nodes still have it. They were only in the pool for `/chain-rpc` and `/v1`. They are the fallback for `/chain-api`, and only after both Feather nodes fail. A normal chain-api call still comes from Feather. node1.gonka.ai stays off this path. It is pruned at the same height, so it cannot return that transaction either. A response carries `X-Rpc-Node` with the public name of whoever answered (Feather RPC #1, Hyperfusion, 6block, and so on). Two short explainers went up: [English](https://youtu.be/HA7gG2nEuKw), [Russian](https://youtu.be/u1RLkgsxLHk).

**November.** **112.1M** requests from October 22 through November 19, 29 days. About **3.87M** a day. Peak day **November 13, 4.82M**. November 13–19: **31.4M**. About **64** requests a second on the morning of November 20. October 19–21 had already rolled off the 30-day chart, so those three days are not in the 112.1M. Report No.4's 84.1M was the 25 days from September 24, peak 3.84M. The daily rate and the peak day were both higher by November.

The compound routing map. The gateway checks each upstream, and under each upstream each API path clients actually need, and keeps an in-memory map of which route is alive on which node. If a node is up but one route is dead, only that route is marked down. The node stays in the pool for everything else. Old transactions still prefer Feather. Community nodes are the fallback only after Feather cannot serve the height. One evening `/v1/epochs/current/participants` returned 404, "active participants not found", including for older epochs, while a single upstream still had the current epoch and the other RPC routes were returning 200. The gateway was answering from a node that had not caught the epoch. That route moved, and a current-epoch participant read the next morning returned the set. gonka.gg's indexer sends its chain reads here.

The transaction index that morning held **120.6M** transactions. Hardware snapshots were past a billion rows. Epoch performance and slashing sit beside them. An address page and a hardware history come from that index. The raw node is the fallback, not the first stop.

The chart only keeps 30 days, so June through mid-November is not one counter. From November 20 through December 19 the same chart is **112.1M** requests, about **4.7M** a day. On the morning of December 8 one Feather upstream stopped advancing, for about five hours, `catching_up` set, while a large share of status calls were still landing on it. Traffic stayed on the nodes that were moving. That node took **v0.2.16-post5** the same morning and caught up. That release fixes a denial-of-service issue in CosmWasm and hardens CometBFT and the Cosmos SDK.

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/ULKBJ8tjJEbB43Y.png)

As of the pull for this note the index holds **120.8M** transactions (120,790,556) and **1.96 billion** hardware snapshots (1,961,964,290), across **38,538** hardware nodes. Epoch-performance rows: 399,025. Slashing events: 6,253. The transaction count barely moved from the 120.6M on the morning of November 20. The hardware snapshots, from "past 1 billion" to 1.96 billion, are the change. The chain that morning of the capture was in epoch 488, block height around 7,527,035.

## G-Meter

[meter.gonka.gg](https://meter.gonka.gg) · [compare](https://meter.gonka.gg/compare) · [the API](https://meter.gonka.gg/api/compare)

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/0BCb8t5eGj57v5B.png)

Already probing brokers before August. The job is simple: is this broker actually up, how slow, what does it cost, without trusting the landing page.

**August.** `/compare` in the nav. The aggregate "failed tests %" is explained against the latest-run broker list, because the history still includes older underpayment failures. Front QA on Limits, Providers, and the pricing UI. Live `/v1/models` prices, a shared price scale, the compare page in the CIS languages, a phone pass on the probe log and the providers layout. DeepSeek-V4-Flash added to the active lineup. Probes are not fired at a broker for a model they do not list. Hyperfusion and Gonkarouter were not probed for DeepSeek. OpenBroker (`api.openbroker.gonka.gg`) added as its own broker, OpenBroker by Gonka Labs. DeepSeek via the proxy writes a cached network summary and a broker summary, refreshed after probes. At a glance, the broker note opens from a message icon, including a plain "billing unavailable".

**September.** eterial.ai on the board. **11** brokers. Active models: MiniMax M2.7, DeepSeek V4 Flash, GLM-5.3 Flash. Kimi marked deprecated after the network dropped it as a PoC model. Compare uses the lowest Gonka rate, not the average. The average was making Gonka look more expensive than the cheapest public quote. The dashboard stopped pulling the heavy live-price payload on every refresh. Proxy probes hit the API host, not the marketing site. Those checks had been failing for the wrong reason.

**October.** It is no longer one page with tabs. Every view has a URL: trends, providers, limits, history, compare, a model, a log. Broker names on those pages stay on meter. The outbound link sits on that broker's own page. Open a name and you get the latest check, then the public 24-hour gateway volume from gonka.gg. A devshard operator, an allowlisted wallet with its own escrow gateway, gets that gateway's inferences and tokens. Proxy and OpenBroker are split. The page uses each product's own total, not the combined Labs row on the inference tab. Someone who only rides OpenBroker gets their book inside OpenBroker, labeled as that. A node plus a broker key is not in those public stats. The page says so and does not invent a count. "See all stats" goes to the inference tab. "Visit broker" is the link that leaves the site.

Paste a meter URL into Telegram and you get a card: title plus a 1200×630 image, with health, uptime, failed, latency, and tokens when the public stats have them. The homepage, compare, and each broker page each get their own.

Trends, Providers, and Compare stay on MiniMax, DeepSeek, and GLM. Kimi is off those pills. A quick check is about 30 chat calls, roughly once an hour. Fired back to back, that burst is over a small RPM cap, and a 429 was being scored as downtime. Chat calls are spaced, about 30 a minute. A cap at 40 or 60 is enough. Limits are lighter, about 15 to 18 calls, with one long output.

**November.** Compare is one public JSON response, also at `/api/metrics/compare`. USD per 1M tokens. Gonka's rate is the lowest broker price from the latest check, which is what the page divides by. The market side is the OpenRouter average used for the multiplier, plus the median drawn on the track. Each model includes the Gonka low, high, and average, the market average and median, and the provider rows behind those averages. A partner page can render it without scraping HTML. A broker wrote in because their page read as if MiniMax were the only model on the bench, while they serve the lineup. The page now says which models the check covered. Model lists across brokers were brought onto one set. New brokers went on the board. If the broker is an OpenBroker user, the page includes that broker's own usage, with the same split as October.

## GG Wallet

[github.com/gonkalabs/ggwallet](https://github.com/gonkalabs/ggwallet) · [Chrome Web Store](https://chromewebstore.google.com/detail/gg-wallet/elicodfmaffbndngiifcpmammicgjidd), version **0.2.1**

![](https://resource.inkdown.me/assets/11g/tk4ZX4b2sHaSu/O54JCZ37Luv9FJe.png)

Same address as gonka.gg and Chat. Send, stake, names, governance, and the mailbox. No second account.

Chain v0.2.16 started charging 1 ngonka per gas on paid messages. The wallet was still attaching `0ngonka`, so sends died with insufficient fee. Votes stay free. 0.2.0 on October 8:

- Paid transactions (send, stake, IBC, contracts, proposal deposits, the inferenced runner) use that minimum. Vote-only requests are left alone.
- If a site asks the wallet to sign a Gonka transaction with a fee that is too low, the sign document is raised before you review it.
- Gas simulation was short by a hair. A send asked for **96,526** gas and used **96,667**. Headroom is a slider from 1.0× to 3.0×. 2.0× is the recommended setting. Under 1.5× is marked as too low. The confirm screen shows the multiplier, the gas limit, and the fee in GNK.
- Max no longer sends the whole balance. The fee comes out of spendable GNK, and vesting coins cannot pay it. Review stops the send when the amount plus the fee is more than the spendable balance, instead of failing on chain after you confirm.

Keplr's Gonka export is a hex private key, not a 12- or 24-word phrase, and it cannot be turned back into one. Import accepts the hex and signs with it. The address matches the Keplr Gonka account. That wallet has no recovery phrase to reveal later. A phrase import still works the same way.

Chat inside the extension is the October section above.

# Total budget allocation breakdown

## USDT — 70,000 total

Infrastructure and operating expenses for 6 months

| Category | Amount (USDT) |
| --- | ---: |
| **Server Infrastructure** | **40,000** |
| Bare-metal + cloud compute (Gonka.gg, Proxy, RPC) | 18,850 |
| Data egress + bandwidth | 9,500 |
| CDN / Cloudflare / edge caching | 3,400 |
| Managed storage, backups, disaster recovery | 4,700 |
| Monitoring, observability, domains, SSL, emails | 3,550 |
| **Development & Operations** | **30,000** |
| Team Compensation | 18,300 |
| AI coding tools + subscriptions | 4,500 |
| QA, load testing, security | 3,500 |
| Legal / compliance | 1,200 |
| App Store / Play, communications, PM, docs | 2,500 |
| **Total USDT** | **70,000** |

## GNK — 330,000 total

| Category | Amount (GNK) | Comment |
| --- | ---: | --- |
| Team Compensation | 208,000 | Linear vesting 180 days, on-chain |
| Devshard escrow, product testing, promotions, free inference providing | 122,000 | Linear vesting 180 days, on-chain |

Feedback is welcome in the thread.

**Gonka Labs**

Gonka Labs: [https://gonkalabs.com](https://gonkalabs.com)

Explorer: [https://gonka.gg](https://gonka.gg)

OpenBroker: [https://openbroker.gonka.gg](https://openbroker.gonka.gg)

Pulse: [https://pulse.gonka.gg](https://pulse.gonka.gg)

Proxy: [https://proxy.gonka.gg](https://proxy.gonka.gg)

Workspaces: [https://proxy.gonka.gg/workspaces](https://proxy.gonka.gg/workspaces)

PTD: [https://ptd.gonka.gg](https://ptd.gonka.gg)

Chat: [https://chat.gonka.gg](https://chat.gonka.gg)

x402: [https://x402.gonka.gg](https://x402.gonka.gg)

RPC: [https://rpc.gonka.gg](https://rpc.gonka.gg)

G-Meter: [https://meter.gonka.gg](https://meter.gonka.gg)

Wallet: [https://github.com/gonkalabs/ggwallet](https://github.com/gonkalabs/ggwallet)

GitHub: [https://github.com/gonkalabs](https://github.com/gonkalabs)
