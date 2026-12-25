---
title: "#2576 — [BUG] proxy: a certificate renewed after setup-ssl.sh stopped waiting is never installed"
source: https://github.com/gonka-ai/gonka/issues/2576
issue_number: 2576
synced_at: 2026-12-25T14:53:24Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] proxy: a certificate renewed after setup-ssl.sh stopped waiting is never installed
    <span class="issues-number">#2576</span>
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

`setup-ssl.sh` waits up to 5 minutes for a renewed certificate. If the renewal finishes later, or `proxy` restarts during the wait, `proxy-ssl` holds the new certificate but `proxy` never fetches it. Every later attempt is refused with `500`, and nginx keeps the old certificate past its expiry date.

## Motivation

The new certificate exists and matches the local key. Only the last step, the download, is never tried again.

## Impact

- Who is affected: operators who run `proxy` with `proxy-ssl` (`NGINX_MODE=https|both` and `CERT_ISSUER_DOMAIN`).
- Is the effect network-wide or limited: limited to that host's HTTPS endpoint.
- Likelihood: edge case. It takes a renewal slower than 5 minutes (for example, slow DNS propagation) or a restart of `proxy` while it waits.
- Affected components: `proxy/setup-ssl.sh`.
- I found this by reading the code and reproduced it with the stubbed issuer in `proxy/setup-ssl_test.sh`. I have not seen it on a live host.

## Detailed description

Paths at `upgrade-v0.2.18` (`bbacdbe78`), default settings:

1. The local certificate has 30 days left. `setup-ssl.sh renew-if-needed` posts `/v1/certs/orders/{id}/renew` and polls the bundle 60 times, 5 s apart.
2. The poll ends or the container restarts. `proxy-ssl` finishes the renewal in the background and sets the order to `completed` with a new expiry date.
3. On the next attempt the local certificate still needs renewal, so the script posts `/renew` again. `RenewCertificate` (`proxy-ssl/internal/issuer/issuer.go`) refuses, because the order's certificate is valid for more than 30 days: `certificate does not need renewal yet`, sent as `500`.
4. The script exits 1 on any status other than `200` and `404`. The loop in `proxy/entrypoint.sh` repeats step 3.

With a 90-day certificate the refusals last about 60 days, and the installed certificate expires after 30.

Workaround: delete `cert.pem` from the SSL directory. The next attempt then recovers the certificate from the order.

## Possible fix

When the renewal is refused, download the order's bundle and install it if it matches the local key and is not the installed certificate. `recover_certificate_from_order` already does most of this for a missing `cert.pem`. I have a patch with tests.

</div>

---

> 🔄 **Auto-synced** from [Issue #2576](https://github.com/gonka-ai/gonka/issues/2576) every hour.
