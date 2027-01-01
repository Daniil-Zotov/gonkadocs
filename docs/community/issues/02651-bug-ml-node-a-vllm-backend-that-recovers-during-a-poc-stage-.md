---
title: "#2651 — [BUG] ML node: a vLLM backend that recovers during a PoC stage gets nonces assigned to the running backends"
source: https://github.com/gonka-ai/gonka/issues/2651
issue_number: 2651
synced_at: 2027-01-01T11:26:00Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] ML node: a vLLM backend that recovers during a PoC stage gets nonces assigned to the running backends
    <span class="issues-number">#2651</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/gulldan">@gulldan</a> opened 2026-12-31 04:10 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-31 04:10 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

`init_generate` in `mlnode/packages/api/src/api/inference/pow_v2_routes.py` numbers the PoC groups over the backends that are healthy at the moment of the call. When a backend is unhealthy at the first start of a stage and healthy at a repeated start, it gets a number from a different numbering than the running backends, and its nonces are ones that are assigned to them.

## Motivation

The API node repeats the start without a stop when a node reports `MIXED` in the same stage (`StartPoCNodeCommandV2.Execute`), which lets a recovered backend join the stage. With the current numbering it joins, but its nonces are assigned to the backends that already run.

## Impact

- Who is affected (hosts, developers, validators): hosts whose ML node runs at least two vLLM backends.
- Is the effect network-wide or limited: limited to the affected node; its repeated nonces are computed twice and stored once.
- Likelihood (common, intermittent, or edge case): edge case, by reading the code; there is no data from live nodes.
- Affected components: `mlnode/packages/api`.

## Detailed description

How to reproduce, with the route called in a unit test and mock backends that answer 409 while they generate:

1. Configure backends 5001, 5002 and 5003 (`vllm_backend_ports`), with 5002 unhealthy (`vllm_healthy`).
2. `POST /api/v1/inference/pow/init/generate`: 5001 gets `group_id=0, n_groups=2`, 5003 gets `group_id=1, n_groups=2`. Together they cover every nonce of the node.
3. Make 5002 healthy and repeat the request: 5001 and 5003 answer 409 and keep their numbers, 5002 gets `group_id=1, n_groups=3`.

Expected: 5002 gets nonces that no other backend of the node produces. Actual: each nonce of 5002 also belongs to 5001 or 5003.

Evidence:

- The numbering: [`init_generate`](https://github.com/gonka-ai/gonka/blob/b4b5664de78019902bb8d3708d11ff7487d4e457/mlnode/packages/api/src/api/inference/pow_v2_routes.py#L97-L115) and [`get_healthy_backends`](https://github.com/gonka-ai/gonka/blob/b4b5664de78019902bb8d3708d11ff7487d4e457/mlnode/packages/api/src/api/proxy.py#L290-L292).
- The nonce formula, `node_id + group_id * n_nodes + x * n_groups * n_nodes`: [`NonceIterator`](https://github.com/gonka-ai/gonka/blob/b4b5664de78019902bb8d3708d11ff7487d4e457/mlnode/packages/pow/src/pow/compute/utils.py#L191-L206). The vLLM plugin uses the same formula at v0.2.1.
- The repeated start without a stop: [`StartPoCNodeCommandV2.Execute`](https://github.com/gonka-ai/gonka/blob/b4b5664de78019902bb8d3708d11ff7487d4e457/decentralized-api/broker/node_worker_commands.go#L318-L319).
- A repeated nonce is skipped: [`addToLocalStorage`](https://github.com/gonka-ai/gonka/blob/b4b5664de78019902bb8d3708d11ff7487d4e457/decentralized-api/internal/server/mlnode/post_generated_artifacts_v2_handler.go#L300-L304).

The numbering was reproduced in the unit test. The plugin and the API node were read, not run.

</div>

---

> 🔄 **Auto-synced** from [Issue #2651](https://github.com/gonka-ai/gonka/issues/2651) every hour.
