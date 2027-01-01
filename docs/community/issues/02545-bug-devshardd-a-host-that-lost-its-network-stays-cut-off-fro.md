---
title: "#2545 — [BUG] devshardd: a host that lost its network stays cut off from its peers for hours"
source: https://github.com/gonka-ai/gonka/issues/2545
issue_number: 2545
synced_at: 2027-01-01T11:26:11Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] devshardd: a host that lost its network stays cut off from its peers for hours
    <span class="issues-number">#2545</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/yaUrich">@yaUrich</a> opened 2026-12-22 08:30 UTC</span>
    <span class="issues-meta-item">1 comment</span>
    <span class="issues-meta-item">Updated 2026-12-28 11:25 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

After a host comes back from a network loss, its peers cannot attach to it for up to 2 h 48 min. Each peer first tries escrows that no longer exist, one by one. `versiond` on the host allows 2 such misses per minute per IP and answers every other Attach from that IP with `429`, `too many escrow lookups`.

I track this and the check of the fix on DevNet in paranjko/external-test-lab#427.

## Motivation

The network is back and the host works, but its peers and the gateway cannot open a session to it. The more old escrows a peer still holds, the longer this lasts.

## Impact

- Who is affected: the host that lost its sessions, its peers, and a gateway that shares an IP with a peer.
- Is the effect network-wide or limited: limited to that host, in both directions.
- Likelihood: intermittent. It follows a lost session when the peers hold old escrows.
- Affected components: `versiond` (origin lookup limiter), `devshardd` (`PeerConn` Attach).

## Detailed description

Setup: Community DevNet, `versiond:0.2.16-devshard-v6`, `devshardd` `v6.1.0-rc3`. The older `v6.0.0` is still approved and runs next to it on every host. It took under 1 % of the requests on the three hosts I checked.

| UTC | Host | Peer | Old escrows tried | `429` answers | First to last `429` | Old escrows per minute |
|---|---|---|---|---|---|---|
| 21.12, 19:46 | A | 1 | 326 | 4405 | 168 min | 1.94 |
| 21.12, 19:46 | A | 2 | 232 | 3168 | 117 min | 1.97 |
| 21.12, 19:46 | A | 3 | 222 | 3076 | 112 min | 1.97 |
| 19.12, 18:37 | B | 1 | 45 | 377 | 22 min | 1.99 |
| 19.12, 18:37 | C | 1 | 10 | 93 | 5 min | 1.97 |

- Host A had no network for about 55 min on 21.12. The table starts when the network was back. What broke the sessions on 19.12 was not checked.
- The rate matches the limit of 2 per minute in every case, so the number of old escrows sets the delay.
- Both versions share the limit. On 21.12 the almost idle `v6.0.0` held 488 of the 780 old escrows, so it delayed `v6.1.0-rc3` too.
- Host A had the same problem with its own Attach calls to four peers: 224 to 291 old escrows each, 111 to 147 min.
- The `devshardd` of each peer tried every old escrow once, and the host answered `escrow is not open on this host`. I looked up five of them on the chain: all are gone (`"found":false`).
- A gateway on the same IP as peer 1 got 506 of the `429` answers. It had only 2 old escrows of its own.

Log of peer 2, the first lines after the network was back:

```text
19:46:02.751 peer rpc attach door is gone; trying another escrow  door=17318
19:46:02.869 peer rpc attach door is gone; trying another escrow  door=11432
19:46:02.980 peer rpc attach failed  error="unavailable: 429 Too Many Requests"
```

Where it comes from:

- The limit is 2 misses per minute per IP ([`origin_lookup.go` L24](https://github.com/gonka-ai/gonka/blob/f12526a671d838ea4c349accdaf7192caba78637/versioned/internal/proxy/origin_lookup.go#L24)). Over it, every Attach from the IP gets `429` ([`proxy.go` L282](https://github.com/gonka-ai/gonka/blob/f12526a671d838ea4c349accdaf7192caba78637/versioned/internal/proxy/proxy.go#L282)).
- The peer takes its escrows in no particular order ([`peerconn_door.go` L164](https://github.com/gonka-ai/gonka/blob/f12526a671d838ea4c349accdaf7192caba78637/devshard/transport/peerconn_door.go#L164)), and each one that is gone costs a miss.
- The limiter is the same file in `devshard/v6.1.0`, `main`, `upgrade-v0.2.18` and `devshard/v7` on 22.12.2026.

In the `versiond` log of a peer this looks like `door is gone` and `429 Too Many Requests`, as above.

Possible fix: try the newest escrow first, and drop escrows that are gone from the chain.

Related:

- #2349 and #2386 cover escrows the host still finds but whose epoch is closed. By the diff of #2386, an escrow that is gone from the chain still counts as a miss.
- qdanik/gonka#119 changes the retry pause and the logging after this `429`.

</div>

---

## 💬 Comments (1)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/yaUrich">@yaUrich</a></span>
    <span class="issues-meta-item">commented 2026-12-28 11:25 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>This also happens without a network loss: a restart of the proxy in front of the host is enough. On 28.12.2026 I replaced the Caddy container on two DevNet hosts. Their peers lost their sessions, and <code>v6.0.0</code> began to try old escrows.</p>
<table>
<thead>
<tr>
<th></th>
<th>Host D</th>
<th>Host E</th>
</tr>
</thead>
<tbody>
<tr>
<td>Proxy restarted, UTC</td>
<td>10:11:16</td>
<td>10:15:10</td>
</tr>
<tr>
<td>Old escrows tried by the slowest peer</td>
<td>83</td>
<td>42</td>
</tr>
<tr>
<td>Time that peer got <code>429</code></td>
<td>42 min</td>
<td>21 min</td>
</tr>
<tr>
<td><code>429</code> answers to its peers, <code>v6.0.0</code></td>
<td>946</td>
<td>529</td>
</tr>
<tr>
<td><code>429</code> answers to its peers, <code>v6.1.0-rc3</code></td>
<td>272</td>
<td>130</td>
</tr>
<tr>
<td>Votes of these peers against it, <code>payload_fetch_err</code></td>
<td>52</td>
<td>16</td>
</tr>
</tbody>
</table>
<ul>
<li>The rate is the same as before, about 2 old escrows per minute.</li>
<li><code>v6.1.0-rc3</code> tried no old escrows itself. It got <code>429</code> because the limit is per IP and <code>v6.0.0</code> had used it up. All the votes came from <code>v6.1.0-rc3</code>. I left out one validator that has no network path to host D and voted against it before the restart too.</li>
<li>The chain counted 5 invalid answers for host D in that epoch, and 0 or 1 in each of the four epochs before. For host E it was 2, which is usual.</li>
<li>A third host went through the same restart without this delay.</li>
</ul>
<p>So any host that updates or restarts its proxy can be hit, not only one that lost its network.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2545](https://github.com/gonka-ai/gonka/issues/2545) every hour.
