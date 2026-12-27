---
type: CommandRun
title: SSH journalctl inspection of design-journal systemd units on pve
description: Remote host 10.1.2.1, checking user@501 service (PID 9278) logs and process state
resource: agentmemory://observation/obs_mx8zz5fn_7d6f37e7829b
tags: ["systemd user services", "journalctl log inspection", "design journal indexer", "ZFS diff change journal", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-04T13:06:23.171521+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

Retrieved systemd journal logs via SSH from a Proxmox VE host named pve. The logs show the nightly design journal indexer finishing successfully with over 3.2 million names indexed, while the ddupdate DNS update service consistently fails due to a missing /usr/bin/ddupdate executable. PID 9278 is confirmed as the user systemd instance managing these services.

## Facts
- SSH command executed against root@10.1.2.1 with ConnectTimeout=10, timeout 120s, duration 53750ms, status ok
- PID 9278 is a systemd user instance under user@501.service on host pve
- design-journal-index.service (Nightly inode/name index diff for /beta/design) completed successfully
- Indexed 3,295,899 names in 297s, output written to /home/davec/.local/share/design_journal/index_20261204_033039.tsv
- Index job consumed 31.908s CPU time, 853.5M memory peak; reported 376 index journal rows (0 inodes lost names, 376 gained)
- design-journal.service (Snapshot + zfs diff change journal for /beta/design) runs hourly; latest shown at 04:00:40 with 0 journal rows and 169 snapshots
- ddupdate.service repeatedly fails with exit-code 203/EXEC because /usr/bin/ddupdate does not exist

## Concepts
- systemd user services
- journalctl log inspection
- design journal indexer
- ZFS diff change journal
- SSH remote command execution

## Files
- `/home/davec/.local/share/design_journal/index_20261204_033039.tsv`
- `/usr/bin/ddupdate`

_Importance: 5 · Confidence: 1_
