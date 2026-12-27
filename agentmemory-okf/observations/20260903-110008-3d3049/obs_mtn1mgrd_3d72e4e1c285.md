---
type: CommandRun
title: Kill stray KiloUsageBar processes, keep launchd-managed copy
description: Terminal cleanup of duplicate KiloUsageBar processes
resource: agentmemory://observation/obs_mtn1mgrd_3d72e4e1c285
tags: ["process management", "launchd", "pgrep", "commandrun"]
timestamp: 2026-09-04T14:22:27.668846+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to terminate stray old copies of KiloUsageBar while preserving the launchd-managed process (PID 59576). After killing PIDs 31531 and 31283, pgrep verified that only the intended launchd-managed instance at /Users/davec/.hermes/scripts/KiloUsageBar remains running.

## Facts
- Killed PIDs 31531 and 31283 via kill -9
- Remaining process is PID 59576 at /Users/davec/.hermes/scripts/KiloUsageBar
- pgrep confirmed only the launchd-managed copy (59576) survives

## Concepts
- process management
- launchd
- pgrep

## Files
- `/Users/davec/.hermes/scripts/KiloUsageBar`

_Importance: 5 · Confidence: 1_
