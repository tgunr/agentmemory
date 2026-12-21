---
type: CommandRun
title: SSH probe of Samba host 10.1.2.1: /beta dirs, smbd log, active clients
description: Checked Samba share paths, smbd log tail, and smbstatus sessions during troubleshooting
resource: agentmemory://observation/obs_mw7wvqq5_3ecd33250585
tags: ["Samba smbd", "smbstatus client sessions", "Winbind gid allocation failure", "WORKGROUP domain SID fetch failure", "SMB3_11 signing", "SSH remote diagnostics", "Samba 共享服务排障", "commandrun"]
timestamp: 2026-11-08T14:12:16.778418+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

Diagnostic SSH probe confirmed the Samba share directories /beta and /beta/design exist and are owned by davec, with /beta/design freshly modified at 08:09 on Nov 8. smbd (Samba 4.22.11-Debian) restarted at 08:09:31 and logged Winbind/domain-SID failures for WORKGROUP while still accepting two davec client sessions (from 192.168.88.128 and 10.1.2.7) over SMB3_11. The Winbind gid errors and dynamic-interface warnings are the notable anomalies, though active access is functioning.

## Facts
- Ran over SSH (BatchMode, 20s timeout) as root@10.1.2.1; exit code 0
- /beta is drwxr-xr-x owned by davec:davec, 15 links, 16 bytes, mtime Nov 5 12:25
- /beta/design is drwxr-xr-x owned by davec:davec, 67 links, 83 bytes, mtime Nov 8 08:09 (recently modified)
- Samba version 4.22.11-Debian-4.22.11+dfsg-0+deb13u1
- smbd started ~2026/11/08 08:09:31 and is "waiting for connections"
- smbd log warnings: messaging_dgm_get_unique failed (No such file or directory), "Failed to fetch domain sid for WORKGROUP", "Could not get a gid out of winbind" for pdb_create_builtin_alias, failed to create BUILTIN\Administrators and BUILTIN\Users groups (Can Winbind allocate gids?)
- Allowed connections from 10.1.2.7 (08:09:33) and 192.168.88.128 (08:09:37)
- smbd_addr_changed warnings: no interface present for if_index 2 and if_index 13 with dynamic option
- smbstatus -b shows two davec/davec sessions: PID 50494 from 192.168.88.128:53966 and PID 50178 from 10.1.2.7:51855, both SMB3_11, encryption "-", signing partial(AES-128-GMAC)

## Concepts
- Samba smbd
- smbstatus client sessions
- Winbind gid allocation failure
- WORKGROUP domain SID fetch failure
- SMB3_11 signing
- SSH remote diagnostics
- Samba 共享服务排障

## Files
- `/beta`
- `/beta/design`
- `/var/log/samba/log.smbd`

_Importance: 5 · Confidence: 1_
