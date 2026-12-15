---
type: CommandRun
title: Check backupd system logs
description: Searching for backup failures or errors in the last 5 days
resource: agentmemory://observation/obs_mxfzxwx5_6eeb61ab47bc
tags: ["macOS system logs", "backupd", "launchservices", "commandrun"]
timestamp: 2026-12-09T10:39:48.713434+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

The user inspected system logs for the 'backupd' process to identify potential backup issues. A specific error related to launchservices registration was found, though its direct impact on backup completion is unconfirmed from this single line.

## Facts
- Command executed: log show --predicate 'process == \"backupd\"' --last 5d
- The logs revealed a failure in com.apple.launchservices:registration
- Error message: "Failed to get unit 9024 from store [REDACTED]"

## Concepts
- macOS system logs
- backupd
- launchservices

_Importance: 4 · Confidence: 1_
