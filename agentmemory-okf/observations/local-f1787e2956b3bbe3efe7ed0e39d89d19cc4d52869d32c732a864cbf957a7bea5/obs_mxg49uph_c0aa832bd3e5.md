---
type: CommandRun
title: Remote Samba status and lock inspection via SSH
description: Ran smbstatus on root@10.1.2.1 to check active SMB connections and file locks
resource: agentmemory://observation/obs_mxg49uph_c0aa832bd3e5
tags: ["Samba", "smbstatus", "SMB file locks", "Time Machine sparsebundle", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-09T12:41:04.181589+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH command was run against 10.1.2.1 to gather Samba connection and file lock information using smbstatus. The output revealed active SMB3_11 sessions for user davec and several locked files, including a Time Machine sparsebundle band file and various OwnCloud source files. This matters for diagnosing open file handles, potential lock contention, and active backup or sync activity on the Samba server.

## Facts
- Executed SSH command to root@10.1.2.1 with BatchMode and 8s connect timeout
- Samba version 4.22.11-Debian-4.22.11+dfsg-0+deb13u1 running on the remote host
- Five active SMB3_11 sessions for user davec from IPv6 and IPv4 sources including 192.168.88.24 and 10.1.2.7
- TimeMachine sparsebundle iMacM1.sparsebundle/bands/2b locked (RDWR, LEASE(RWH)) by PID 2256348
- Multiple OwnCloud and project files locked read-only (LEASE(RH)) by PID 1464424 under /var/www and /alpha shares
- Command completed successfully in 32894ms with no error

## Concepts
- Samba
- smbstatus
- SMB file locks
- Time Machine sparsebundle
- SSH remote command execution

## Files
- `/var/www/archive/owncloud.1/data/davec/files/Sources/factor-clean/basis/checksums/ripemd`
- `/tmpool/timemachine/iMacM1.sparsebundle/bands/2b`
- `/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts`

_Importance: 5 · Confidence: 1_
