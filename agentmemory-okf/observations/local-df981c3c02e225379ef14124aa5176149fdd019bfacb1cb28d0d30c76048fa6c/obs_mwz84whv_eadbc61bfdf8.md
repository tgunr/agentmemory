---
type: CommandRun
title: Check macOS Time Machine backup status
description: Executed tmutil status to inspect system backup progress
resource: agentmemory://observation/obs_mwz84whv_eadbc61bfdf8
tags: ["macOS backup", "tmutil", "Time Machine", "fsck", "commandrun"]
timestamp: 2026-11-27T16:57:06.691526+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 2
confidence: 1
---
# Summary

The terminal command tmutil status was executed to check the current state of the macOS backup process. The system is currently performing a file system health check (fsck) as part of the backup phase.

## Facts
- BackupPhase is currently HealthCheckFsck
- ClientID is com.apple.backupd
- Running status is 1 (active)
- DestinationID is 013BC2A8-691C-47A6-B530-B38A927B7F0E

## Concepts
- macOS backup
- tmutil
- Time Machine
- fsck

_Importance: 2 · Confidence: 1_
