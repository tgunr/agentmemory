---
type: CommandRun
title: SSH grep Samba log for Media.localized errors on pve.local
description: Ran terminal command via SSH to inspect /var/log/samba/log.mini
resource: agentmemory://observation/obs_my220tcn_5d80eee49160
tags: ["Samba smbd logging", "SMB/CIFS AFP_AfpInfo stream", "/var/log/samba/log.mini", "Proxmox VE SSH diagnostics", "commandrun"]
timestamp: 2026-12-24T21:08:59.159272+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

An SSH command was run against pve.local to search the Samba mini log for Media.localized references and surrounding context lines 3640-3720. The output reveals repeated AFP_AfpInfo stream open failures for Media.localized paths under media/itunes/Music, alongside frequent directory entry and qfsinfo log messages, indicating noisy Samba logging around a client accessing iTunes media. No changes were made; this was a diagnostic read-only inspection.

## Facts
- Command executed: ssh -o ConnectTimeout=10 root@pve.local grep/awk on /var/log/samba/log.mini
- Tool: terminal, status ok, duration 1059 ms, no error
- Repeated smbd errors: synthetic_pathref opening [...Media.localized:AFP_AfpInfo] failed
- smbd_dirptr_get_entry mask=[Media.localized] found Media.localized entries appear frequently
- Multiple smbd_do_qfsinfo log lines at timestamp 15:04 on 2026/12/24
- Output truncated after showing lines 3640-3720 range and later log entries

## Concepts
- Samba smbd logging
- SMB/CIFS AFP_AfpInfo stream
- /var/log/samba/log.mini
- Proxmox VE SSH diagnostics

## Files
- `/var/log/samba/log.mini`

_Importance: 5 · Confidence: 1_
