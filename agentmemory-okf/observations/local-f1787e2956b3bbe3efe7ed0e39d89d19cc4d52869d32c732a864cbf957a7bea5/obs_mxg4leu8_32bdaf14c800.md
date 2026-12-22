---
type: CommandRun
title: Killed stuck Time Machine backupd via SSH on pro.local
description: Remote terminal command executed on pro.local
resource: agentmemory://observation/obs_mxg4leu8_32bdaf14c800
tags: ["Time Machine backupd", "SSH remote command execution", "kill -9 process termination", "smbfs mount", "APFS local snapshot", "commandrun"]
timestamp: 2026-12-09T12:50:03.488785+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A remote SSH command was executed on pro.local to inspect and terminate a long-running Time Machine backupd process (PID 98985, running over 9 days). The kill -9 signal succeeded, though backupd-helper (PID 79347) persisted afterward. The output also confirmed an active SMB Time Machine share and a read-only local APFS snapshot from 2026-12-09.

## Facts
- SSH command ran on pro.local with BatchMode and 15s ConnectTimeout
- Process 98985 (backupd) had elapsed time 09-19:30:43 before termination
- sudo -n kill -9 98985 returned exit code 0
- After 3 second sleep, backupd-helper PID 79347 remained running
- Time Machine SMB share mounted at //davec@SAMBA._smb._tcp.local./timemachine (smbfs, nobrowse)
- Local APFS Time Machine snapshot mounted read-only for 2026-12-09-064825
- Command completed in 46653 ms with exit code 0 and no errors

## Concepts
- Time Machine backupd
- SSH remote command execution
- kill -9 process termination
- smbfs mount
- APFS local snapshot

_Importance: 5 · Confidence: 1_
