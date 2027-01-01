---
title: "#2649 — [BUG] ML node: the download subprocess keeps running after the 24-hour download timeout"
source: https://github.com/gonka-ai/gonka/issues/2649
issue_number: 2649
synced_at: 2027-01-01T11:26:00Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] ML node: the download subprocess keeps running after the 24-hour download timeout
    <span class="issues-number">#2649</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/gulldan">@gulldan</a> opened 2026-12-31 02:34 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-31 02:34 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

When the 24-hour wait for the download subprocess times out, `ModelManager._download_model` (`mlnode/packages/api/src/api/models/manager.py`) sets the error `Download timeout after 24 hours` and the status `PARTIAL`, but does not terminate the subprocess. The subprocess runs in its own session (`start_new_session=True`) and keeps running.

## Motivation

The manager reports the download as over while its subprocess is alive. After that `cancel_download` refuses the task, because it is not `DOWNLOADING`, and `add_model` accepts the model again and replaces the `DownloadTask` that holds the process. The neighbouring paths do terminate the subprocess: cancellation and an unexpected error through `DownloadTask.cancel()`, a stall through `terminate_subprocess_for_retry()`.

## Impact

- Who is affected: hosts, on an ML node where one download attempt runs longer than 24 hours.
- Is the effect network-wide or limited: limited to that ML node.
- Likelihood: edge case, one download attempt has to run for 24 hours. Not observed on a live node.
- Affected components: ML node API, `ModelManager` in `mlnode/packages/api`.

## Detailed description

The `except asyncio.TimeoutError` branch of `_download_model` ([`manager.py`, lines 381-390](https://github.com/gonka-ai/gonka/blob/b4b5664de78019902bb8d3708d11ff7487d4e457/mlnode/packages/api/src/api/models/manager.py#L381-L390)) writes a log line, sets `error_message` and `cancelled` and leaves the loop; the function then sets `PARTIAL`. Nothing there calls `DownloadTask._terminate_process_tree`.

Reproduced on `upgrade-v0.2.18` at `b4b5664`, in a container of the `vllm/vllm-openai:v0.34.0` image without network (Python 3.12.3, pytest 7.4.4). Two tests call `_download_model` and make its 24-hour `asyncio.wait_for` time out, so nothing waits 24 hours.

1. A fake subprocess with pid 4242 and `returncode = None`, `psutil.Process` and `psutil.wait_procs` patched, the wait times out at once. The status is `PARTIAL` and the error is `Download timeout after 24 hours`, then `psutil_process.assert_called_once_with(4242)` fails:

   ```
   AssertionError: Expected 'Process' to be called once. Called 0 times.
   ```

2. A real child process (`python3 -c "import time; time.sleep(120)"`) started in place of the download command, with the manager's own `stdout`, `stderr` and `start_new_session=True`; the wait times out after 50 ms:

   ```
   AssertionError: the manager reports status='PARTIAL', error='Download timeout after 24 hours', but the download subprocess is still sleeping (leader of its own session: True)
   ```

</div>

---

> 🔄 **Auto-synced** from [Issue #2649](https://github.com/gonka-ai/gonka/issues/2649) every hour.
