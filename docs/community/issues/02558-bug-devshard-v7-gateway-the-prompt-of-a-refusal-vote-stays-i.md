---
title: "#2558 — [BUG] devshard v7 gateway: the prompt of a refusal vote stays in the database after the vote is over"
source: https://github.com/gonka-ai/gonka/issues/2558
issue_number: 2558
synced_at: 2026-12-23T02:35:01Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] devshard v7 gateway: the prompt of a refusal vote stays in the database after the vote is over
    <span class="issues-number">#2558</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/qdanik">@qdanik</a> opened 2026-12-22 20:44 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-22 20:44 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span></div>
</div>

<div class="issues-content" markdown="1">
# [BUG] devshard v7 gateway: the prompt of a refusal vote stays in the database after the vote is over

## Summary

When a host refuses a nonce, the gateway stores the user's prompt in the table `owed_refusal_votes`, because the vote is posted only after the refusal deadline and has to survive a restart. The prompt should leave the store when the vote is over. On `devshard/v7` it often does not: some votes never have their row deleted, and when a row is deleted its text stays readable in the database files.

## Motivation

The store is meant to hold a prompt for about a minute, until the vote is posted. A prompt that stays longer is user text kept for no purpose, and it is copied with every archive of the storage directory that `docs/runbook.md` ("Backup and restore") tells an operator to take.

## Impact

- Who is affected (hosts, developers, validators): users of a gateway whose requests a host refused, and the operator who stores their text. Hosts and the chain are not affected.
- Is the effect network-wide or limited: limited to each gateway's own store, SQLite or Postgres. Reading it needs access to that store.
- Likelihood (common, intermittent, or edge case): common for the text left in the files, which happens to every refusal vote. A row that is never deleted needs one of the cases below.
- Affected components: `devshard/cmd/gateway` (`store`, `timeouts`, `api`, `engine`, `registry`).

## Detailed description

**1. A deleted row's text stays in the files.**

- SQLite: `DELETE` frees the space without clearing it, because the connection does not set `secure_delete`, so the text stays until a later write reuses the space. The write-ahead log `gateway.db-wal` keeps a second copy until it is overwritten or truncated.
- Postgres: `DELETE` leaves the row as a dead tuple until a vacuum. The table is small, so it rarely reaches the threshold of the server's autovacuum.

**2. The row is not deleted at all until the next start.** `escrowVotes.registerRefusal` (`api/timeouts.go`) pays the owed-vote book only from inside the refusal's own `Run`, when that run ends with `Done` and no successor. Nothing pays it when the vote ends in another way:

- the host confirms the nonce, and the refusal is handed off to an execution vote, which does not read the prompt;
- the nonce is finished or closed, and the action is cancelled;
- the escrow closes, and its lane is dropped;
- the third failed round chains a successor vote, and that successor ends (#2360 fixes this case);
- the vote ends before `engine/settle_post.go` has written the row, because the row is written after the vote is scheduled.

**3. A delete can be lost.** `OwedVotes` puts saves and deletes in one queue of 1024 writes and drops a write when the queue is full. A dropped delete, or one the database refused, is not tried again.

How to reproduce the first point on SQLite:

1. Run the gateway from `devshard/v7` with the SQLite store and send a request with a recognisable plain ASCII text to a host that refuses it.
2. Wait until the refusal vote is posted, about a minute later, and check that `SELECT count(*) FROM owed_refusal_votes` returns 0.
3. Run `strings gateway.db gateway.db-wal | grep '<the recognisable text>'`. The text is still there.

I reproduced all three points with unit tests against the store, the schedule and the vote poster, not on a live gateway. The pull request that fixes this issue adds those tests.

What should stay as it is: the table itself and the replay after a restart. A vote that is still owed needs its prompt, because verifiers decline a refusal without it and the host is then paid in full.

</div>

---

> 🔄 **Auto-synced** from [Issue #2558](https://github.com/gonka-ai/gonka/issues/2558) every hour.
