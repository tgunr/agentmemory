---
type: CommandRun
title: tmutil status check shows Time Machine not running
description: Terminal command tmutil status 2&>1 executed successfully
resource: agentmemory://observation/obs_mwz7wb1b_2886a831dfbd
tags: ["Time Machine backup", "tmutil", "macOS backup status", "commandrun"]
timestamp: 2026-11-27T16:50:25.631315+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 3
confidence: 1
---
# Summary

The terminal command tmutil status was executed to check Time Machine backup status. The output indicates Time Machine is not currently running (Running = 0) with no backup in progress (Percent = -1). The command completed successfully with exit code 0 in 81ms.

## Facts
- Command: tmutil status 2&>1
- Exit code: 0, duration: 81ms, status: ok, no error
- ClientID: com.apple.backupd, Percent: -1, Running: 0
- Task ID: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c

## Concepts
- Time Machine backup
- tmutil
- macOS backup status

_Importance: 3 · Confidence: 1_
