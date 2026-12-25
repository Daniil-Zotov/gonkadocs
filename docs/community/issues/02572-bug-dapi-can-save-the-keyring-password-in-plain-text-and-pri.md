---
title: "#2572 — [BUG] DAPI can save the keyring password in plain text and print it on restart"
source: https://github.com/gonka-ai/gonka/issues/2572
issue_number: 2572
synced_at: 2026-12-25T20:39:05Z
template: issues-main.html
---

<div class="issues-detail-header">
  <h1 class="issues-detail-title">
    <span class="issues-status issues-status-open"><svg viewBox="0 0 16 16"><path d="M8 9.5a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"/><path d="M8 0a8 8 0 1 1 0 16A8 8 0 0 1 8 0ZM1.5 8a6.5 6.5 0 1 0 13 0 6.5 6.5 0 0 0-13 0Z"/></svg></span>
    [BUG] DAPI can save the keyring password in plain text and print it on restart
    <span class="issues-number">#2572</span>
  </h1>
  <div class="issues-detail-meta">
    <span class="issues-meta-item">Open</span>
    <span class="issues-meta-item"><a href="https://github.com/vitaly-andr">@vitaly-andr</a> opened 2026-12-23 13:57 UTC</span>
    <span class="issues-meta-item">0 comments</span>
    <span class="issues-meta-item">Updated 2026-12-24 17:53 UTC</span>
  </div>
  <div class="issues-labels" style="margin-top: 8px;"></div>
</div>

<div class="issues-content" markdown="1">
## Summary

I found that DAPI can write the password for the host's key store to its static configuration file during the first configuration migration. When the container starts again, it can print that password in the startup log.

## Motivation

DAPI hides the password in the message that confirms it loaded the environment variable. The startup script prints the saved configuration separately.

## Impact

This affects hosts that had a password set during migration and kept the resulting file. Copies of the configuration and container logs can contain the password.

## Detailed description

`ConfigManager.Write` saves the static settings as YAML. The password field has a rule that excludes it from JSON, but the YAML writer uses a different set of rules and includes the field.

Once DAPI has recorded that migration is complete, it skips that write on subsequent starts. The old value can remain in the file. The container's `init-docker.sh` script prints the existing file before DAPI loads the current environment settings.

Some hosts keep the password only in this file and do not set `KEYRING_PASSWORD`. For them the file holds the only copy, so a fix has to keep reading it there.

Related: #2301, #2554, #2555

Fix: #2303

</div>

---

> 🔄 **Auto-synced** from [Issue #2572](https://github.com/gonka-ai/gonka/issues/2572) every hour.
