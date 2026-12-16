---
type: CommandRun
title: Analyze backupd system logs
description: Examining macOS backupd process logs for errors or cancellations
resource: agentmemory://observation/obs_mxg02yxa_d079a1d1318f
tags: ["macOS system logs", "XPC connection", "backupd", "process management", "commandrun"]
timestamp: 2026-12-09T10:43:44.590014+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

The agent executed a filtered log search for the 'backupd' process over the last 2 days to diagnose backup issues. The output reveals frequent XPC connection invalidations caused by client processes exiting or cancelling, suggesting potential instability in the backup client or communication channel.

## Facts
- Command used: log show --predicate 'process == \"backupd\"' --last 2d
- Logs indicate multiple XPC connection invalidations
- Invalidations occur because client processes (e.g., PID 963, PID 2545, PID 8579) cancelled connections or exited
- Logs show a pattern of repetitive connection failures between backupd and various client PIDs

## Concepts
- macOS system logs
- XPC connection
- backupd
- process management

## Files
- `/var/log/system.log`

_Importance: 4 · Confidence: 1_
