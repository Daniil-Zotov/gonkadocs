---
title: "#2578 — [BUG] proxy-ssl: after one failed renewal an order can never be renewed again"
source: https://github.com/gonka-ai/gonka/issues/2578
issue_number: 2578
synced_at: 2026-12-26T01:20:08Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] proxy-ssl: after one failed renewal an order can never be renewed again
    <span class="issues-number">#2578</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/chenyiheng162-byte">@chenyiheng162-byte</a> opened 2026-12-24 06:54 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-24 06:54 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">

## Summary

When a certificate renewal fails once, `proxy-ssl` leaves the order in status `renewing` for good. Every later renewal request for that order is refused, and `proxy` keeps retrying the same order until the certificate expires.

## Motivation

One short outage at the DNS provider or at the ACME server should cost one retry, not the certificate.

## Impact

- Who is affected: operators who run `proxy` with `proxy-ssl` (`NGINX_MODE=https|both` and `CERT_ISSUER_DOMAIN`).
- Likelihood: one temporary failure is enough, for example a DNS provider or ACME error, or a restart of `proxy-ssl` while a renewal runs.
- Is the effect network-wide or limited: limited to that host.
- Affected components: `proxy-ssl`.
- Effect: HTTPS on that host stops being valid at the expiry date. The host itself keeps running.
- I found this by reading the code and reproduced it in unit tests. I have not seen it on a live host.

## Detailed description

Paths at `upgrade-v0.2.18` (`bbacdbe78`); `issuer.go` is the same in `main` and `devshard/v7`.

1. `renewCertificate` (`proxy-ssl/internal/issuer/issuer.go`) sets the status to `renewing`. Its four error paths (key not readable, CSR, provider, bundle not written) log and return without changing it.
2. `RenewCertificate` accepts only `completed`, so the next `POST /v1/certs/orders/{id}/renew` answers `500`.
3. `proxy/setup-ssl.sh` falls back to a new order only on `404`. On `500` it exits 1, and the loop in `proxy/entrypoint.sh` retries the same order.
4. The status is saved to disk and loaded as is, so a restart does not clear it. A restart during a renewal causes the same state.

There is a second problem in the same place. `renewing` is set inside the goroutine, after the request has been answered. A client that asks for the bundle right away can still get the old certificate. It matches the key, so `setup-ssl.sh` takes it for the renewed one.

## Possible fix

Mark a failed or interrupted renewal `failed`, accept a retry for an order that already had a certificate, and set `renewing` before the request returns. I have a patch with tests.

</div>

---

> 🔄 **Auto-synced** from [Issue #2578](https://github.com/gonka-ai/gonka/issues/2578) every hour.
