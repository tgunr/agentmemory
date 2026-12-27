---
type: CommandRun
title: SSH smbstatus check reveals sparsebundle locks and SMB sessions
description: Ran on root@10.1.2.1 via SSH with BatchMode
resource: agentmemory://observation/obs_mxg4lupr_1d53c38b24f7
tags: ["smbstatus", "SMB file locks", "sparsebundle bands", "SMB3_11 protocol", "远程SSH命令执行", "remote SSH command execution", "commandrun"]
timestamp: 2026-12-09T12:50:24.063172+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

A remote SSH command inspected Samba lock and process status on 10.1.2.1. It found that PID 2276465 (user davec, from 192.168.88.128) holds locks on many bands within pro.sparsebundle, while four SMB3_11 sessions are active for davec with partial AES-128-GMAC signing. This indicates an active sparsebundle backup or access in progress.

## Facts
- Command: ssh -o BatchMode=yes root@10.1.2.1 'smbstatus --locks 2>/dev/null | grep -E "sparsebundle" | awk "{print $1, $8}" | sort -u | head; echo ---PIDS---; smbstatus -p 2>/dev/null'
- PID 2276465 holds locks on multiple pro.sparsebundle/bands/* files
- Four active SMB sessions for user davec from 10.1.2.7, 192.168.88.128, and two IPv6 addresses
- Samba version 4.22.11-Debian-4.22.11+dfsg-0+deb13u1
- All connections use SMB3_11 with partial(AES-128-GMAC) signing
- Command completed successfully (exit_code 0, duration 765 ms)

## Concepts
- smbstatus
- SMB file locks
- sparsebundle bands
- SMB3_11 protocol
- 远程SSH命令执行
- remote SSH command execution

_Importance: 3 · Confidence: 1_
