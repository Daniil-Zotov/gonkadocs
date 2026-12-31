---
title: "#2641 — [BUG] ML node unit test `test_download_model_cancelled` terminates the real process with pid 12345"
source: https://github.com/gonka-ai/gonka/issues/2641
issue_number: 2641
synced_at: 2026-12-31T06:49:39Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] ML node unit test `test_download_model_cancelled` terminates the real process with pid 12345
    <span class="issues-number">#2641</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/gulldan">@gulldan</a> opened 2026-12-30 14:16 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-30 14:16 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

`test_download_model_cancelled` in `mlnode/packages/api/tests/unit/test_model_manager.py` gives the code a fake download subprocess with `pid = 12345` and leaves `psutil` real. When the test cancels the download, the code terminates the process tree of that pid: the real process with pid 12345 and its children get SIGTERM, and those still alive after 5 s get SIGKILL.

## Motivation

No workflow runs the ML node tests, so `mlnode/AGENTS.md` requires contributors to run them themselves, for example with `make unit-tests-local` (`pytest -v tests/unit`). That run includes this test.

## Impact

- Who is affected: developers who run the ML node unit tests.
- Is the effect network-wide or limited: limited to the machine that runs the tests. A running network is not affected.
- Likelihood: only when a process with pid 12345 exists and the user who runs the tests may signal it. If the process belongs to another user, the test fails with `psutil.AccessDenied` instead.
- Affected components: ML node API unit tests.

## Detailed description

The test cancels `_download_model`, which handles `CancelledError` with `task_obj.cancel()`. Because the fake subprocess has `returncode = None`, `cancel()` calls `_terminate_process_tree()`: `psutil.Process(12345)`, `terminate()` on it and its children, `psutil.wait_procs(..., timeout=5)`, then `kill()` on the survivors.

To reproduce, in a throwaway container: start processes until one gets pid 12345, then run `pytest tests/unit/test_model_manager.py -k test_download_model_cancelled`.

Results on `upgrade-v0.2.18` at `b4b5664`, in a container without network:

| Process with pid 12345 | Test | The process afterwards |
|---|---|---|
| `sleep 300`, same user as the tests (root) | `1 passed` | ended, exit status 143 (SIGTERM) |
| ignores SIGTERM and has a child | `1 passed` in 5.28 s | exit status 137 (SIGKILL), its child 143 |
| `sleep 300` owned by root, tests run as uid 65534 | `1 failed`, `psutil.AccessDenied: (pid=12345)` | still alive |

Eleven other tests in the file use the same fake pid and do not reach this code today. In a run of the unit tests and the model route tests with `psutil.Process` replaced by a recorder, this is the only test that asks for a pid it made up; the route tests ask for the download subprocesses they started themselves.

</div>

---

> 🔄 **Auto-synced** from [Issue #2641](https://github.com/gonka-ai/gonka/issues/2641) every hour.
