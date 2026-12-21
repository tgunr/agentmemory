---
type: CommandRun
title: Time Machine log search reveals insufficient disk space errors
description: Searched com.apple.TimeMachine subsystem logs for full/quota/space errors over last 24h
resource: agentmemory://observation/obs_mwz7x6i0_d6f44a0bcad2
tags: ["Time Machine backup failure", "insufficient disk space", "macOS system logs", "backupd process", "local snapshot space", "commandrun"]
timestamp: 2026-11-27T16:51:06.408224+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 5
confidence: 1
---
# Summary

A broader Time Machine log search was executed to find the actual disk full or quota message. The search returned multiple "Insufficient free space after thinning all available backups" errors showing only 47.78 GB free against a 100 GB minimum requirement, plus a BACKUP_FAILED_NO_SPACE_FOR_LOCAL_SNAPSHOT error, confirming Time Machine backups are failing due to insufficient local disk space.

## Facts
- Command: log show --predicate 'subsystem == "com.apple.TimeMachine"' --last 24h --style compact | grep -i -E 'full|quota|space|insufficient|no room|cannot|could not complete' | tail -20
- Command duration: 14809 ms, exit code 0, no error
- Repeated error: "Insufficient free space after thinning all available backups - free space: 47.78 GB, minimum free space: 100 GB" occurring on 2026-11-26 and 2026-11-27
- Error: "Backup failed: BACKUP_FAILED_NO_SPACE_FOR_LOCAL_SNAPSHOT (50)" on 2026-11-27 00:30:17
- Affected process: backupd (PIDs 289 and 91983)
- Additional non-critical error: failed to read sticky exclusion extended attribute for Xcode DerivedData path, error 2 No such file or directory

## Concepts
- Time Machine backup failure
- insufficient disk space
- macOS system logs
- backupd process
- local snapshot space

## Files
- `/var/log/system.log (via log show command)`

_Importance: 5 · Confidence: 1_
