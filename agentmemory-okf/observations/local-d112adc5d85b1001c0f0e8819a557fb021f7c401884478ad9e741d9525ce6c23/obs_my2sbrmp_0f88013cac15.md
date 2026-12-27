---
type: CommandRun
title: System health check: agentmemory directory, disk, crashes, and process uptime
description: Cron task cron:df2ba22a5941:8175fa38d44e4fd293a6e6778f647e64, turn local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
resource: agentmemory://observation/obs_my2sbrmp_0f88013cac15
tags: ["system health check", "JavaScript heap out of memory", "agentmemory crash logs", "process uptime", "commandrun"]
timestamp: 2026-12-25T09:25:20.161513+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was executed to check the health of the agentmemory system. It verified the summary directory has over 10k entries, confirmed ample disk space (13% used on 3.8T), identified repeated JavaScript heap out-of-memory crashes in the agentmemory log, and recorded that the agentmemory process (PID 2060549) has been running since December 19, 2026.

## Facts
- Directory /home/davec/.startup/basic-memory/summary/agentmemory contains 10736 items, owned by davec:davec, drwxr-xr-x
- /home/davec disk: 3.8T total, 459G used, 3.3T available, 13% used
- agentmemory.log contains multiple FATAL ERROR: Reached heap limit / JavaScript heap out of memory and Aborted entries (lines 17727, 18022, 18041, 20882, 20899)
- PID 2060549 (agentmemory process) started Sat Dec 19 16:48:07 2026
- Command completed successfully in 1025ms with exit code 0 and no error

## Concepts
- system health check
- JavaScript heap out of memory
- agentmemory crash logs
- process uptime

## Files
- `/home/davec/.startup/basic-memory/summary/agentmemory`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/agentmemory.log`

_Importance: 5 · Confidence: 1_
