---
type: CommandRun
title: SMB Time Machine share mount test via SSH
description: Ran remote command on pro.local to enumerate and test-mount SMB shares on 10.1.2.1
resource: agentmemory://observation/obs_mxg4edya_f901019ba6b2
tags: ["SMB mounting", "mount_smbfs", "SMB share permissions", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-09T12:44:35.746596+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH command to pro.local enumerated SMB shares on 10.1.2.1 and attempted to mount the TimeMachine2 share at /tmp/tm2test. The mount succeeded but a write test failed with "Operation not permitted," indicating the share is mounted read-only or the user lacks write permission. The filesystem was cleanly unmounted afterward.

## Facts
- SSH command to pro.local used BatchMode=yes with ConnectTimeout=8
- smbutil view lists two shares: TimeMachine2 (Time Machine Backups (tank)) and TimeMachine (Time Machine Backups)
- mount_smbfs -N //davec@10.1.2.1/TimeMachine2 /tmp/tm2test succeeded; mount owned by davec:staff
- touch /tmp/tm2test/.write-test failed: Operation not permitted (share appears read-only or permission-restricted)
- diskutil unmount /tmp/tm2test succeeded
- Command was flagged as "delete in root path" and auto-approved by smart approval; exit_code 0, duration 31529 ms

## Concepts
- SMB mounting
- mount_smbfs
- SMB share permissions
- SSH remote command execution

## Files
- `/tmp/tm2test`

_Importance: 5 · Confidence: 1_
