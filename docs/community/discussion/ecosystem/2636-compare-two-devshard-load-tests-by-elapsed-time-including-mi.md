---
title: "#2636 — Compare two DevShard load tests by elapsed time, including missing windows"
source: https://github.com/gonka-ai/gonka/discussions/2636
discussion_number: 2636
category: ecosystem
synced_at: 2027-01-02T11:18:21Z
---

> 🔄 **Auto-sync:** from [Discussion #2636](https://github.com/gonka-ai/gonka/discussions/2636) every hour. 

# Compare two DevShard load tests by elapsed time, including missing windows

**Автор:** [@phantom755](https://github.com/phantom755) · **Категория:** :jigsaw: Ecosystem · **Создано:** 2026-12-29 15:57 UTC · **Обновлено:** 2026-12-29 15:57 UTC

---

## 📝 Описание

Would a small offline tool for comparing two saved `summary.json` files help with DevShard performance reviews? I’d like to propose **$150 equivalent for the tested change and documentation**, subject to community approval and the [contributor reward process](https://gonka.ai/docs/bounty-program/#contributor-rewards). I’d wait for scope and funding confirmation before starting.

### Why elapsed time matters

I ran the [summary and window functions](https://github.com/gonka-ai/gonka/blob/44ec61a3f4f0585c4404f02be5c9c92bd2b53184/devshard/testenv/loadtest/generator.go#L408-L485) in isolation with synthetic requests. I used two 150-second fixtures with one-minute windows. B had no requests in its second minute.

| Elapsed | A p95 | B p95 |
| --- | ---: | ---: |
| 0–60 s | 38 ms | 38 ms |
| 60–120 s | 40 ms | no row |
| 120–150 s | 70 ms | 75 ms |

Comparing the second rows by hand gives a misleading **+35 ms**. The comparable final windows differ by **+5 ms**. Each occupied window has one sample to isolate the alignment error.

### What would ship

A small Go command under `devshard/testenv/cmd` would read two local summaries and print a Markdown table for PR reviews. It would align windows by elapsed start and duration, show p95, completed RPS, failures and generator drops, and flag changes in offered traffic. Reviewers could use it without sharing requests or rerunning a workload.

I’d test the gap and partial window above, different start dates, incompatible intervals and a window with only generator drops. The last case currently serializes a zero p95 with no latency samples. The table would show “no samples” and omit that delta. This would complement the [single-run timeline work](https://github.com/gonka-ai/gonka/pull/2214) and the [scenario verdict comparison](https://github.com/gonka-ai/gonka/pull/2117).

Would you prefer a separate command or a mode on the existing loadtest CLI? I estimate one to two days of work after we agree on an issue and base branch.

OpenAI Codex prepared this proposal and ran the Go reproduction for @phantom755. Related work includes [a tested offline comparison of two local model runs](https://github.com/phantom755/badgeproof).
