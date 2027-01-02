---
title: "#2643 — [BUG] ML node: the download stall monitor restarts a healthy slow download, then stops watching"
source: https://github.com/gonka-ai/gonka/issues/2643
issue_number: 2643
synced_at: 2027-01-02T07:51:11Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] ML node: the download stall monitor restarts a healthy slow download, then stops watching
    <span class="issues-number">#2643</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/gulldan">@gulldan</a> opened 2026-12-30 14:27 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-30 14:27 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

The stall monitor of a model download counts only complete files. A download in which no file completes for `MODEL_DOWNLOAD_STALL_TIMEOUT` (600 s by default) is treated as stalled and restarted, although bytes are arriving. After this first restart the monitor ends, so a download that then really stalls stays `DOWNLOADING` for up to 24 hours.

## Motivation

The first defect makes the node restart downloads that are fine. The second leaves it without the model: while the status is `DOWNLOADING`, the API node does not start the download again (`checkNodeModels` in `decentralized-api/internal/modelmanager/mlnode_background_manager.go`).

## Impact

- Who is affected: hosts whose ML node downloads a model over a link on which no file completes within ten minutes. `snapshot_download` fetches eight files at a time, so for 5 GB files that is a link slower than about 67 MB/s (about 530 Mbit/s) when eight such files share it equally. This is arithmetic, not a measurement.
- Is the effect network-wide or limited: limited to that ML node and that model.
- Likelihood: the needless restart depends on file sizes and link speed. A stall after a restart is an edge case. I have no numbers from live nodes.
- Affected components: ML node API (`api/models`).

## Detailed description

`_get_repo_cache_size` in `mlnode/packages/api/src/api/models/manager.py` returns `size_on_disk` from `scan_cache_dir`, which counts a file once it is linked into `snapshots/`. Until then huggingface_hub writes it to `blobs/<etag>.incomplete`, and the size the monitor sees does not change. When it has not changed for the stall timeout, `_monitor_download_progress` terminates the subprocess and leaves its loop (`break`). `add_model` is the only place that starts the monitor, so the next attempts run unwatched. The retry loop has an outcome for repeated stalls, `Download stalled after 3 retries`, which a second stall never reaches.

The second defect limits the damage of the first, so replacing the `break` alone makes things worse: the healthy download below is then terminated on every attempt and ends as `PARTIAL` after four of them.

To reproduce on an ML node (from the code, I did not run it on one): set `MODEL_DOWNLOAD_STALL_TIMEOUT=60` and download a model whose weight file takes longer than two minutes to arrive. The log shows `Download stalled` and a second attempt while the partial file is growing.

Measured on `upgrade-v0.2.18` at `b4b5664` in a container without network, with the node's own `ModelManager` and real download subprocesses. The stall check ran every second instead of every 60.

A healthy download: the real `snapshot_download` fetches one 120 MiB file at 4 MiB/s from a local HTTP server that answers like Hugging Face, `MODEL_DOWNLOAD_STALL_TIMEOUT=5`.

| Time | What happened |
|---|---|
| 0.2 s | attempt 1 started |
| 7.0 s | attempt 2 started, after the monitor terminated attempt 1 |
| 34.9 s | `DOWNLOADED` |

A download that makes no progress: `snapshot_download` sleeps in the subprocess, `MODEL_DOWNLOAD_STALL_TIMEOUT=2`.

| Time | What happened |
|---|---|
| 0.2 s | attempt 1 started |
| 4.0 s | attempt 2 started, after the monitor terminated attempt 1 |
| 90.1 s | still `DOWNLOADING`, the subprocess of attempt 2 alive, the monitor ended |

Not checked: a real Hugging Face download, the Xet backend (`hf-xet` is in the lock file), a full ML node image.

</div>

---

> 🔄 **Auto-synced** from [Issue #2643](https://github.com/gonka-ai/gonka/issues/2643) every hour.
