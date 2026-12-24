---
title: "#2568 — [BUG] Proof of Compute challenges apply the participant blocklist inconsistently"
source: https://github.com/gonka-ai/gonka/issues/2568
issue_number: 2568
synced_at: 2026-12-24T18:56:33Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] Proof of Compute challenges apply the participant blocklist inconsistently
    <span class="issues-number">#2568</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-23 13:57 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-23 13:57 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

I found that the inference module can record work from a blocked participant during a Proof of Compute (PoC) challenge. It rejects ordinary PoC submissions from the same participant.

## Motivation

The rules in `params.proto` say the blocklist applies to every PoC transaction. I expect the same restriction to apply when a participant responds to a challenge and when a validator reviews that response.

## Impact

This affects challengers and the participants they challenge. If the participant passes the challenge, the chain can pay them the amount set aside for it. Recording the work alone does not guarantee payment.

## Detailed description

The challenge handler checks that the sender is a registered participant. Registration and eligibility to submit PoC work are separate checks. The blocklist applies to challenge votes but is missing from the check for submitted work.

The regression test `TestPoCChallengeStoreCommit_RejectsBlockedParticipant` in #1997 expects the handler to reject a commit from a blocked participant.

Related: #1811, #1828

Fix: #1997

</div>

---

> 🔄 **Auto-synced** from [Issue #2568](https://github.com/gonka-ai/gonka/issues/2568) every hour.
