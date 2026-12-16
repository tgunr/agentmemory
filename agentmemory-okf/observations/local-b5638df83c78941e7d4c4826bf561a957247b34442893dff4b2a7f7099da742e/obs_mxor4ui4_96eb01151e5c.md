---
type: CommandRun
title: Check agent memory directory size
description: Monitoring system resource usage via terminal
resource: agentmemory://observation/obs_mxor4ui4_96eb01151e5c
tags: ["resource monitoring", "disk usage", "process management", "commandrun"]
timestamp: 2026-12-15T13:43:11.212733+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 3
confidence: 1
---
# Summary

The agent executed a composite command to verify a running process and check the disk usage of the agent memory storage. This appears to be part of a resource monitoring or cleanup routine.

## Facts
- The command checked if process 10061 was still running.
- The directory /tmp/am-scrub/agentmemory is currently consuming 207M.
- The command execution took approximately 240 seconds.

## Concepts
- resource monitoring
- disk usage
- process management

## Files
- `/tmp/am-scrub/agentmemory`

_Importance: 3 · Confidence: 1_
