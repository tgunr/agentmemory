---
type: CommandRun
title: Diagnosed uv lock holders on ~/.cache/uv/.lock
description: Ran lsof/ps via terminal tool to inspect processes holding the uv cache lock
resource: agentmemory://observation/obs_murbiang_4c0e3c0d2189
tags: ["uv lock contention", "process inspection", "lsof", "~/.cache/uv/.lock", "commandrun"]
timestamp: 2026-10-02T18:49:56.329527+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

Executed a shell diagnostic script to identify processes holding the uv cache lock at ~/.cache/uv/.lock. The output shows seven sleeping uv processes, each with one child and one open cache file descriptor, all with alive parents. Two processes have been running for over 43 hours, suggesting long-lived or possibly stalled uv instances holding the lock.

## Facts
- 7 uv processes hold ~/.cache/uv/.lock: PIDs 38594, 73171, 73175, 76151, 76333, 76578, 76749
- All lock-holding processes are sleeping (stat=S or Ss); none running (R) or zombie (Z)
- All parent processes are alive; parent PIDs include 75717 and 71383
- Each uv process has exactly 1 child and exactly 1 file descriptor under ~/.cache/uv/
- Two oldest processes ran for ~2 days 5 hours (PID 73171/73175) and ~2 days 8 hours (PID 76151)
- Command completed successfully: exit_code=0, duration=4.41s, stdout_bytes=1188

## Concepts
- uv lock contention
- process inspection
- lsof
- ~/.cache/uv/.lock

## Files
- `~/.cache/uv/.lock`

_Importance: 5 · Confidence: 1_
