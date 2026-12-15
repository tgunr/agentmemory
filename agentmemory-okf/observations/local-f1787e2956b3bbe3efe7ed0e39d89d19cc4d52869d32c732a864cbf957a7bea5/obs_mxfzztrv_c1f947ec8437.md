---
type: CommandRun
title: Inspect TimeMachine logs
description: Querying macOS system logs for TimeMachine subsystem errors
resource: agentmemory://observation/obs_mxfzztrv_c1f947ec8437
tags: ["macOS system logs", "TimeMachine", "SMB mount errors", "Bonjour resolution", "com.apple.TimeMachine", "commandrun"]
timestamp: 2026-12-09T10:41:17.947885+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

The user inspected the last 2 days of TimeMachine system logs to diagnose connectivity or permission issues. The logs reveal widespread 'Operation not permitted' errors and Bonjour resolution failures for multiple SMB volumes hosted on 'SAMBA'.

## Facts
- Command used: log show --predicate 'subsystem == "com.apple.TimeMachine"' --last 2d
- Multiple 'Operation not permitted' errors encountered when reading capabilities for various volumes.
- Bonjour resolution failures detected for several SMB shares: davec, alpha, beta, 3cl, www, mcp, zips, design, projects, ai.
- Affected SMB host: SAMBA

## Concepts
- macOS system logs
- TimeMachine
- SMB mount errors
- Bonjour resolution
- com.apple.TimeMachine

## Files
- `/Volumes/davec`
- `/Volumes/alpha`
- `/Volumes/beta`
- `/Volumes/3cl`
- `/Volumes/www`
- `/Volumes/mcp`
- `/Volumes/zips`
- `/Volumes/design`
- `/Volumes/projects`
- `/Volumes/ai`

_Importance: 5 · Confidence: 1_
