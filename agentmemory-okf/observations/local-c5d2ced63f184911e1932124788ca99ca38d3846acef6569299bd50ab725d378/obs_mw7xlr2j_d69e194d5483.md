---
type: CommandRun
title: Remote Samba diagnostics via SSH
description: Ran session, process, log, and error checks on root@10.1.2.1
resource: agentmemory://observation/obs_mw7xlr2j_d69e194d5483
tags: ["Samba SMB session monitoring", "smbd process diagnostics", "SSH remote command execution", "commandrun"]
timestamp: 2026-11-08T14:32:30.280453+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

Executed a diagnostic SSH command against a remote host to inspect active Samba sessions, count smbd processes, list recent Samba log files, and grep for errors. The output shows two healthy SMB3_11 sessions for user davec, six smbd processes, and no recent errors in the target machine's Samba log.

## Facts
- Command ran over SSH to root@10.1.2.1 with BatchMode and 5s connect timeout
- Samba version 4.22.11-Debian-4.22.11+dfsg-0+deb13u1
- 2 active SMB sessions by user davec from 192.168.88.128 and 10.1.2.7, both SMB3_11 with partial AES-128-GMAC signing
- 6 smbd processes running
- /var/log/samba/ contains log.mini, log.mini.old, log., log.winbindd, log.wb-SAMBA, log.rpcd_lsad
- No error/denied/refus/EAGAIN/Resource matches found in /var/log/samba/log.192.168.88.128
- Exit code 0, no SSH errors

## Concepts
- Samba SMB session monitoring
- smbd process diagnostics
- SSH remote command execution

## Files
- `/var/log/samba/log.192.168.88.128`
- `/var/log/samba/log.mini`
- `/var/log/samba/log.winbindd`
- `/var/log/samba/log.wb-SAMBA`
- `/var/log/samba/log.rpcd_lsad`

_Importance: 5 · Confidence: 1_
