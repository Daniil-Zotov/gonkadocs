---
title: "#2484 — Gateway: one slow timeout vote holds up every other vote of its escrow"
source: https://github.com/gonka-ai/gonka/issues/2484
issue_number: 2484
synced_at: 2026-12-18T06:45:21Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    Gateway: one slow timeout vote holds up every other vote of its escrow
    <span class="issues-number">#2484</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-17 17:31 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-17 19:30 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
When a host does not answer a request, the gateway asks the other hosts of the escrow to vote on whether it failed. It can run 64 such votes at once, but on `devshard/v7` the votes of one escrow run one at a time. One slow vote makes all the others wait.

### What I saw

I ran `devshard/v7` on the load stand: one escrow, five hosts, 32 requests per second. One host stopped answering for two and a half minutes, and 139 of its requests went to a refusal vote.

- Half of the votes waited 85 seconds or more before they could start. The longest wait was 184 seconds.
- Only 4 of the 139 started within five seconds.
- One vote took 70 seconds. The other hosts had voted at once. The rest of the time went on sending the result to the next host in line, which was the one that had stopped answering.

### Where it comes from

A vote takes the escrow's finalize lock, so that the escrow is not finalized in the middle of it (`beginVote` in `cmd/gateway/registry/timeout_lane.go`). Only one holder fits in that lock, so a vote shuts out the other votes too. A vote that finds the lock taken tries again a second later, and nothing decides who goes next.

Before #2357 only the 15-second sweep took this lock. The votes a request started on its own did not.

### Why it matters

- The escrow pays twice for one request. By the time of the vote, the client already has its answer from another host. If the first host is back by then, the voters pass it the old request. It runs the request, signs a Finish and is paid. So is the host that answered. In this run that happened to 50 requests, between 49 and 198 seconds after the client had its answer. Nobody reads the second answer, and the ML node spends its time on it.
- Whether a host gets a miss depends on when its vote happens to run. In this run 50 votes came so late that the host was back and could show it had started the requests. It got 106 misses, and would have got about 50 more had the votes run on time.
- It can also go against an honest host. Five minutes after the refusal deadline the voters stop asking a host whether it started the request and vote against it. If one host of an escrow is silent long enough, votes on the other hosts can be pushed past that point. I have not reproduced this.
- The tokens reserved for a failed request go back to the escrow only after its vote, and the escrow is not settled while a vote is waiting for its first try.

Clients do not wait for the vote, because the gateway has already sent the request to another host. Latency and errors in my run were the same before and after the fix.

</div>

---

> 🔄 **Auto-synced** from [Issue #2484](https://github.com/gonka-ai/gonka/issues/2484) every hour.
