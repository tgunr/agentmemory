---
type: CommandRun
title: Time Machine backup disk status check
description: Inspected /Volumes/Time Machine for active/incomplete backups while a snapshot was running
resource: agentmemory://observation/obs_mxg0cpk7_0f1648e33d84
tags: ["Time Machine backup", "in-progress backup", "macOS backup volume", "disk usage du", "commandrun"]
timestamp: 2026-12-09T10:51:19.015499+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

The agent checked the Time Machine volume to see whether a backup had completed or was stuck mid-flight. A 1.5T snapshot from 03:48 exists while a new 24G in-progress snapshot is being written, indicating an incremental backup was still running. The exit code 1 is ambiguous and may warrant retry or verification of the backup process.

## Facts
- Time Machine volume mounted at "/Volumes/Time Machine" contains backup snapshot "2026-12-09-034849.previous" sized 1.5T.
- Active/incomplete backup "2026-12-09-045039.inprogress" is currently 24G and was in progress during the check.
- "Backups.backupdb" shows 0B; "backup_manifest.plist" is 25691 bytes dated Dec 9 03:48; "com.apple.TimeMachine.inheritance.plist" dated Jun 12 2025.
- Command ran ~243856 ms (du over the 1.5T volume) and exited with code 1 though stdout listed both snapshots and sizes.
- Command also referenced device path "/Volumes/.timemachine/EC08873A-E6DE-4847-97E7-553E801D180C/../../.timemachine" with stderr suppressed.

## Concepts
- Time Machine backup
- in-progress backup
- macOS backup volume
- disk usage du

## Files
- `/Volumes/Time Machine`
- `/Volumes/Time Machine/2026-12-09-034849.previous`
- `/Volumes/Time Machine/2026-12-09-045039.inprogress`
- `/Volumes/Time Machine/backup_manifest.plist`
- `/Volumes/.timemachine/EC08873A-E6DE-4847-97E7-553E801D180C/../../.timemachine`

_Importance: 4 · Confidence: 1_
