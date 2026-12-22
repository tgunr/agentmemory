---
type: CommandRun
title: SSH status check on iMacM1.local
description: Ran hostname, whoami, and tmutil status via SSH
resource: agentmemory://observation/obs_mxg4govo_38d6903ef76b
tags: ["SSH remote execution", "Time Machine / tmutil", "commandrun"]
timestamp: 2026-12-09T12:46:23.220633+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 2
confidence: 1
---
# Summary

Executed a non-interactive SSH command to imacm1.local to verify remote host identity and Time Machine backup state. The backup daemon is not currently running on the remote machine.

## Facts
- Connected to imacm1.local via SSH with BatchMode and 20s ConnectTimeout
- Remote hostname: iMacM1.local; remote user: davec
- Time Machine backup status: Running = 0, Percent = -1 (backup not running)
- Command exit code: 0, duration 564ms, no error

## Concepts
- SSH remote execution
- Time Machine / tmutil

## Files
- `terminal`

_Importance: 2 · Confidence: 1_
