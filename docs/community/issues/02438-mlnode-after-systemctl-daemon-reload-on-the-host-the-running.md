---
title: "#2438 — mlnode: after `systemctl daemon-reload` on the host the running container loses the GPU; the next vLLM start fails with HTTP 500 while /health stays healthy"
source: https://github.com/gonka-ai/gonka/issues/2438
issue_number: 2438
synced_at: 2026-12-22T22:09:58Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    mlnode: after `systemctl daemon-reload` on the host the running container loses the GPU; the next vLLM start fails with HTTP 500 while /health stays healthy
    <span class="issues-number">#2438</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a> opened 2026-12-14 11:17 UTC</span>
    <span class="issues-meta-item">2 comments</span>
    <span class="issues-meta-item">Updated 2026-12-15 03:06 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span> <span class="issues-label" style="background-color: #4cbc0f; color: #24292f; border-color: #4cbc0f;">up-for-grabs</span> <span class="issues-label" style="background-color: #c2e0c6; color: #24292f; border-color: #c2e0c6;">Priority: Low</span></div>
</div>

<div class="issues-content" markdown="1">
**Version:** MLNode `4.0.0-sigma5` (join default since #2416) and `4.0.0-sigma3`, join compose `deploy/join/docker-compose.mlnode.yml` at `upgrade-v0.2.17` `84a13ec5c`. Observed on testnet-4 (`gonka-testnet-4`, v0.2.17) on 2026-12-12 14:06-14:15 UTC, heights 62457-62556. The same failure happened on testnet1 (`gonka-testnet`) on 2026-12-10 with `4.0.0-sigma2`: 3 out of 3 ML nodes failed the first vLLM start after a model switch.

## Summary

- **3 of 4 testnet-4 ML node containers had lost the GPU without anyone noticing.** Any new process inside them gets `Failed to initialize NVML: Unknown Error`. The vLLM process that was already running keeps serving, and `/health` still reports the GPU as available.
- **The next vLLM start in such a container fails** (model switch, deployment change, `inference/down` + `up`): `Failed to infer device type`, and `inference/up` returns HTTP 500. The watcher then exits, docker restarts the container, and the GPU comes back. Measured cost: **80 s of extra downtime per node per redeploy**.
- **Cause:** the known NVIDIA Container Toolkit issue "Containers losing access to GPUs with error: Failed to initialize NVML: Unknown Error".
  - The join compose requests the GPU through the `--gpus` hook (`deploy.resources.reservations.devices: driver: nvidia`).
  - With the systemd cgroup driver, a `systemctl daemon-reload` on the host drops that device access. It did on 3 of our 4 hosts; host C, with a newer stack, kept it.
  - In the host journals each of these reloads came with a snap refresh, on host A also with an fwupd start.

## Impact on mainnet (~23 h epochs)

- **When it bites:** a model switch, a deployment change from the chain's epoch model (`ResolveModelDeployment` in `broker.go`), or a manual `inference/down` + `up`. Normal epochs are not affected, because PoC runs on the vLLM that is already up: on testnet-4 host D kept its PoC weight in every epoch after losing the GPU (epochs 42-92), host B too (epochs 55-92).
- **Cost:** one HTTP 500 and 80 s of extra downtime per affected node, recovered automatically. A redeploy near PoC start can make the node miss the PoC and lose the epoch reward.
- **Exposure:** any host with the systemd cgroup driver and an older docker/runc/toolkit stack. On testnet-4 that was 3 of 4 hosts, 8 h 48 min to 38 h 31 min after each container started. We cannot measure this on mainnet from outside; a host can check itself with `docker exec <mlnode container> nvidia-smi -L`.

## Evidence

All 4 hosts use cgroup driver `systemd` on cgroup v2:

| host | toolkit / runc / docker | container start (UTC) | systemd reload after start (UTC) | new process in running mlnode | fresh `--gpus all` container |
|---|---|---|---|---|---|
| A | 1.17.3 / 1.2.2 / 27.4.1 | 12-09 11:36 | 12-11 02:07 | `Failed to initialize NVML: Unknown Error` | GPU OK |
| B | 1.17.0 / 1.1.14 / 27.3.1 | 12-09 17:00 | 12-11 02:04 | same | GPU OK |
| C | 1.18.2 / 1.3.4 / 29.2.1 | 12-09 11:39 | 12-11 05:40 | GPU OK | GPU OK |
| D | 1.17.5 / 1.1.14 / 27.3.1 | 12-09 13:19 | 12-09 22:07 | same | GPU OK |

On 2026-12-14 11:09 UTC the mlnode containers on hosts B and D (up since 12-09, no restart) still returned `Failed to initialize NVML: Unknown Error`.

**Controlled run, 14:09-14:10 UTC.** A throwaway `--gpus all` container sees the GPU. 3 s after `sudo systemctl daemon-reload`:
- host A returns `Failed to initialize NVML: Unknown Error`, in that container and in the mlnode container;
- host C still sees the GPU.

**Failure on host A (mlnode sigma5):**
- 14:10:41 `POST /api/v1/stop`. dapi sends `inference/up`, the start fails at 14:11:48, and dapi marks the node `FAILED` (`start inference failed with HTTP 500: {"detail":"vLLM process exited prematurely: None"}`).
- 14:11:52 the watcher hits `unhealthy (count: 3/3)` and calls `os._exit(1)`. At 14:12:27 docker restarts the container (RestartCount 0 → 1), and `nvidia-smi` inside works again.
- The vLLM start at 14:12:56 reaches `vLLM is up` at 14:13:47, so a clean start takes 51 s. The failed attempt plus the restart added 80 s.
```
2026-12-12 14:11:36,229 - api.inference.vllm.runner - INFO - Starting vLLM instance 0 on port 5001 with GPUs 0 (sleep: 0s)
/usr/local/lib/python3.12/dist-packages/torch/cuda/__init__.py:1112: UserWarning: Can't initialize NVML
INFO 12-12 14:11:42 [importing.py:74] Triton is installed but 0 active driver(s) found (expected 1). Disabling Triton to prevent runtime errors.
RuntimeError: Failed to infer device type, please set the environment variable `VLLM_LOGGING_LEVEL=DEBUG` to turn on verbose logging to help debug the issue.
2026-12-12 14:11:52,513 - api.watcher - CRITICAL - Manager InferenceManager has been unhealthy 3 times in a row. Shutting down the application.
```
**Health on host B while the GPU is lost:** `/health` returns `"status":"healthy"` with `"gpu":{"available":true,"count":1,...}`, and `/api/v1/state` reports `"inference_healthy":true`. The uvicorn process opened NVML at start and keeps the handle (`api/health.py` `get_health_data`).

## Root cause

The failure is outside the mlnode code. The failing start used the same `CUDA_VISIBLE_DEVICES` (`with GPUs 0`) as the start that passed after the restart, the child is a fresh `exec` (`api/inference/vllm/runner.py`; the process start code is the same in sigma2, sigma5 and main), and the container had already lost device access before mlnode did anything.

NVIDIA's troubleshooting page explains the mechanism. The `--gpus` hook sets up cgroup device access without runc knowing about it, and on systemd-managed cgroups a `daemon-reload` reapplies the unit and removes that access. Host C, with toolkit 1.18.2 and runc 1.3.4, kept access through two reloads. That is one host, not proof that every newer stack is safe. Tests did not catch it because testermint uses a mock ML node, and no check starts a new GPU process inside a long-running container.

## Steps to reproduce

1. On a host where `docker info` shows `Cgroup Driver: systemd`, with toolkit 1.17.x: `docker run -d --name gpu-test --gpus all --entrypoint sleep ghcr.io/gonka-ai/mlnode:4.0.0-sigma5 600`, then `docker exec gpu-test nvidia-smi -L` lists the GPU.
2. `sudo systemctl daemon-reload`, then `docker exec gpu-test nvidia-smi -L`: `Failed to initialize NVML: Unknown Error`. In an mlnode container that was running during a reload, `POST /api/v1/stop`: the `inference/up` that dapi sends returns HTTP 500.

## Suggested fix

1. **Quickstart** (currently "NVIDIA Container Toolkit installed and configured"): add one of NVIDIA's mitigations, plus the check `docker exec <mlnode container> nvidia-smi -L`. The mitigations: `"exec-opts": ["native.cgroupdriver=cgroupfs"]` in `/etc/docker/daemon.json`, CDI device injection, or explicit `/dev/nvidia*` device nodes.
2. **Join compose:** request the GPUs in a way runc knows about (CDI `nvidia.com/gpu=all`, or explicit device nodes), so that a reload does not remove them.
3. **mlnode watcher:** check NVML from a short-lived child process (for example `nvidia-smi -L` every 60 s) and report unhealthy when it fails. A lost GPU then shows up in monitoring and gets a restart before a redeploy needs it.

</div>

---

## 💬 Comments (2)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/pavel-millcreek">@pavel-millcreek</a></span>
    <span class="issues-meta-item">commented 2026-12-14 11:17 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian severity low, put on v0.2.18. Small change in the mlnode join compose, the mlnode watcher and the Quickstart, fits up-for-grabs.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/Ryanchen911">@Ryanchen911</a></span>
    <span class="issues-meta-item">commented 2026-12-15 03:06 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I can pick this</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2438](https://github.com/gonka-ai/gonka/issues/2438) every hour.
