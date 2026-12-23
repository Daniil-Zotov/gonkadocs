---
title: "#2522 — [BUG] Devshard tests have data races and can time out between connection attempts"
source: https://github.com/gonka-ai/gonka/issues/2522
issue_number: 2522
synced_at: 2026-12-23T23:14:08Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] Devshard tests have data races and can time out between connection attempts
    <span class="issues-number">#2522</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-20 01:24 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-20 01:24 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

I found two data races in the devshard tests. The HTTP/2 tests read the server address while the server is starting, and a log call can read the logger while a test replaces it. A separate test gives a peer less time to connect without shortening the delays between attempts.

## Motivation

A race report or a timeout in these tests says nothing about the code under test: it comes from the way the test starts the server, swaps the logger or waits for a peer. That noise hides real failures.

## Impact

Developers can see a race report during HTTP/2 startup even if the response and shutdown checks pass. The connection test can also fail even when the peer starts accepting requests on time.

## Detailed description

- Run the two `TestStartH2C_` tests in `devshard/server` with `-race`. Both poll `e.Listener` for the address while `StartH2C` assigns that field in another goroutine.
- In `devshard/logging`, call `SetLogger` repeatedly while another goroutine calls `Info`. Both access the same variable without synchronization.
- In `TestFetchPastRefusedDoor_ShortHonestRefusal_Fetches`, the peer refuses the connection request (`Attach`) for 200 ms. The test allows 400 ms in total and expects to fetch the data without voting against the peer. The connection still uses the default randomized retry delays. A retry can fall outside the time left after the refusal ends.

Fix: #2224

</div>

---

> 🔄 **Auto-synced** from [Issue #2522](https://github.com/gonka-ai/gonka/issues/2522) every hour.
