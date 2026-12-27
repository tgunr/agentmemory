---
type: CommandRun
title: Check Hermes process, disk space, and log directory size
description: Terminal diagnostic on macOS host
resource: agentmemory://observation/obs_muo0mkj4_15b6ae913f1c
tags: ["process monitoring", "disk space monitoring", "log directory size", "Electron app", "commandrun"]
timestamp: 2026-09-30T11:22:01.453093+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

Ran a terminal diagnostic to check whether the Hermes Electron app is running, inspect disk space on root and data volumes, and measure the Hermes log directory size. No Hermes processes were detected; the data volume is critically full at 98% capacity while root has ample space, and logs consume 783M.

## Facts
- No Hermes/Electron processes found running (pgrep returned no matches after filtering)
- Root filesystem / has 41Gi available at 25% capacity
- /System/Volumes/Data has 41Gi available at 98% capacity (nearly full)
- ~/.hermes/logs directory totals 783M

## Concepts
- process monitoring
- disk space monitoring
- log directory size
- Electron app

## Files
- `/Users/davec/.hermes/logs`

_Importance: 3 · Confidence: 1_
