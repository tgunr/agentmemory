---
type: CommandRun
title: Check Time Machine backup status
description: Running tmutil status to monitor system backup progress
resource: agentmemory://observation/obs_mwz85ohz_98f5a86cbccf
tags: ["Time Machine", "tmutil", "macOS backup", "commandrun"]
timestamp: 2026-11-27T16:57:42.983084+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to check the status of the macOS Time Machine backup. The output indicates that a backup session is active and currently in the volume preparation phase.

## Facts
- Backup is currently running (Running = 1)
- Current phase is PreparingSourceVolumes
- Destination mount point is /Volumes/Time Machine
- ClientID is com.apple.backupd

## Concepts
- Time Machine
- tmutil
- macOS backup

_Importance: 2 · Confidence: 1_
