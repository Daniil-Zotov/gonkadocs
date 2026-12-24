---
title: "#2502 — proxy-router: exits 1 in NGINX_MODE=https|both when private.key is root:root 0600, the mode setup-ssl.sh and the README certbot hook write"
source: https://github.com/gonka-ai/gonka/issues/2502
issue_number: 2502
synced_at: 2026-12-24T11:41:32Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    proxy-router: exits 1 in NGINX_MODE=https|both when private.key is root:root 0600, the mode setup-ssl.sh and the README certbot hook write
    <span class="issues-number">#2502</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a> opened 2026-12-18 16:53 UTC</span>
    <span class="issues-meta-item">3 comments</span>
    <span class="issues-meta-item">Updated 2026-12-23 23:52 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"><span class="issues-label" style="background-color: #F9EDEA; color: #24292f; border-color: #F9EDEA;">Bug</span> <span class="issues-label" style="background-color: #4cbc0f; color: #24292f; border-color: #4cbc0f;">up-for-grabs</span> <span class="issues-label" style="background-color: #c2e0c6; color: #24292f; border-color: #c2e0c6;">Priority: Low</span></div>
</div>

<div class="issues-content" markdown="1">
**Version:** published image `ghcr.io/gonka-ai/proxy-router:0.2.17` (`sha256:b67ba19b2a7e348162e99878bf53770aa39d424b7958891c199446170d7348e4`, created 2026-12-17 23:25 UTC). The same code is on `main` 92cde294f, `upgrade-v0.2.17` 4f6be8778, `upgrade-v0.2.18` bef5b5d06 and `devshard/v7` 70f5bf043 (the four files below are identical on all of them). Reproduced on gonka-testnet-3, 2026-12-18 10:53 UTC (image built from main) and 16:48 UTC (published image).

## Summary
- **An HTTPS host that switches to proxy-router 0.2.17 cannot start it when `private.key` is root:root 0600.** The container exits 1 with `cat: can't open '/etc/haproxy/ssl/private.key': Permission denied` and goes into a restart loop.
- 0600 is what both documented certificate flows write: `proxy/setup-ssl.sh` writes the key under `umask 077`, and the README certbot deploy hook uses `install -m 0600`.
- proxy-router is the host's only public listener, so the host stops serving inference and peer RPC. Hosts with `NGINX_MODE=http` are not affected.
- The code came to main with gonka-ai/gonka#1792 (11-14) and to `upgrade-v0.2.17` with gonka-ai/gonka#2491 (12-17). The `release/v0.2.17` image starts without the certificate mount, so it does not have this problem.

## Impact
- Mainnet, GET 2026-12-18 11:08 UTC: 10 of 22 participants have an https InferenceUrl, 1,043,294 of 1,381,278 weight (75%). The key file mode on their hosts cannot be seen from outside.

## Evidence
Same harness for both runs: own internal network, the router's bind aliases, env of the host's running proxy, `cap_drop: [ALL]` + `NET_BIND_SERVICE` as in the compose file, `NGINX_MODE=https`, cert mount read-only.

| image | cert.pem | private.key | result |
|---|---|---|---|
| built from main 92cde294f | 0644 uid 1001 | 0644 uid 1001 | running, HAProxy `Loading success.` |
| built from main 92cde294f | 0644 root | 0600 root | exited 1, `Permission denied` on private.key |
| published 0.2.17 b67ba19b | 0644 uid 1001 | 0644 uid 1001 | running, HAProxy `Loading success.` |
| published 0.2.17 b67ba19b | 0644 root | 0600 root | exited 1, `Permission denied` on private.key |

```
-- qa-permprod-p2 status=exited exit=1 restarts=0
     cat: can't open '/etc/haproxy/ssl/private.key': Permission denied
```

## Root cause (code, at bef5b5d06)
- `proxy-router/Dockerfile:29` `USER haproxy` (uid 99). `deploy/join/docker-compose.yml:300` `cap_drop: [ALL]`.
- `proxy-router/entrypoint.sh:3` `set -eu`. In https/both, `entrypoint.sh:372` calls `write_rpc_h2_pem`, and `proxy-router/rpc-h2-cert.sh:25` runs `cat "$cert" "$key" > "$tmp"`. The read fails and the script exits.
- `proxy/setup-ssl.sh:246-247` writes the key under `umask 077`, then `:259` moves it to `private.key`. `proxy/Dockerfile:28` copies the script into the nginx proxy image, which has no `USER` line, so it runs as root. `proxy/README.md:406,420` certbot hook: `install -m 0600 ... private.key`.

## Steps to reproduce
1. Put a cert pair in `secrets/nginx-ssl/`: `cert.pem` root 0644, `private.key` root 0600.
2. Run proxy-router 0.2.17 with the compose settings and `NGINX_MODE=https`.
3. Expected: it starts. Actual: exit 1, `Permission denied` on private.key.

## Workaround for operators
`chmod 0644 secrets/nginx-ssl/private.key` (or `chgrp 99` and 0640). When setup-ssl issues the certificate again it writes the key 0600 (`setup-ssl.sh:246-247`), and the next proxy-router restart fails again.

## Suggested fix
1. Read the key before dropping privileges: run the entrypoint as root, build the PEM, then exec HAProxy as haproxy (su-exec).
2. Or have setup-ssl.sh and the README hook write the key 0640 with group 99.

Regression test: an https case in the proxy-router test job with a root-owned 0600 `private.key`, which must start.

</div>

---

## 💬 Comments (3)

<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/ppdevart-a11y">@ppdevart-a11y</a></span>
    <span class="issues-meta-item">commented 2026-12-18 16:54 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tcharchian severity low, put on v0.2.19. Small change in the proxy-router entrypoint or in <code>proxy/setup-ssl.sh</code>, fits up-for-grabs.</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tonielivegood">@tonielivegood</a></span>
    <span class="issues-meta-item">commented 2026-12-23 02:52 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>I'd like to work on #2502, preserving least privilege and adding regression tests. Could you confirm the intended approach and whether this issue qualifies for a contributor reward?</p>
  </div>
</div>
<div class="issues-comment">
  <div class="issues-comment-header">
    <span><a href="https://github.com/tcharchian">@tcharchian</a></span>
    <span class="issues-meta-item">commented 2026-12-23 23:52 UTC</span>
  </div>
  <div class="issues-comment-body issues-content">
    <p>@tonielivegood Thanks for your interest! Reward eligibility depends on the quality of your implementation and whether the issue is eventually prioritized for inclusion in a release. Even merged PRs don’t automatically qualify for a reward, so we can’t make any guarantees upfront.</p>
<p>That said, contributing is a great way to start building your reputation within the Gonka community.</p>
<p>Please also note that there’s already a PR addressing this issue (#2512), so it’s worth checking it out first to avoid duplicating efforts.</p>
  </div>
</div>

---

> 🔄 **Auto-synced** from [Issue #2502](https://github.com/gonka-ai/gonka/issues/2502) every hour.
