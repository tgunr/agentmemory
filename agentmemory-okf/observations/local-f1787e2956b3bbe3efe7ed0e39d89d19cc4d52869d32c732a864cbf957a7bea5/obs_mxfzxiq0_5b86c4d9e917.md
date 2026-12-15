---
type: CommandRun
title: Inspect Time Machine Configuration and Backups
description: Querying macOS defaults and tmutil for backup status
resource: agentmemory://observation/obs_mxfzxiq0_5b86c4d9e917
tags: ["macOS Time Machine", "tmutil", "SMB network shares", "APFS", "macOS defaults", "commandrun"]
timestamp: 2026-12-09T10:39:30.312482+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

The command executed a series of terminal utilities (defaults, tmutil) to audit the system's Time Machine setup. This provides visibility into backup schedules, destination health, and snapshot history.

## Facts
- Time Machine AutoBackup is enabled with a 3600s interval.
- Backup destination is a network volume: smb://davec@SAMBA._smb._tcp.local./TimeMachine
- Filesystem type of destination is apfs.
- Destination has ~94.7 GB available and ~1.6 TB used.
- Recent backup attempt dates include 2026-12-09 09:40:01 +0000.

## Concepts
- macOS Time Machine
- tmutil
- SMB network shares
- APFS
- macOS defaults

## Files
- `/Library/Preferences/com.apple.TimeMachine.plist`

_Importance: 5 · Confidence: 1_
