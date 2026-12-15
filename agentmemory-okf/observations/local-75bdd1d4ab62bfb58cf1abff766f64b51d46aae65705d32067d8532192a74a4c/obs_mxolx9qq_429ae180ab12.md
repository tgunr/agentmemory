---
type: CommandRun
title: Investigate git-lfs processes
description: Inspecting PID 41626 and 6721 via ps and lsof
resource: agentmemory://observation/obs_mxolx9qq_429ae180ab12
tags: ["git-lfs", "process monitoring", "lsof", "filter-process", "commandrun"]
timestamp: 2026-12-15T11:17:19.634295+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 3
confidence: 1
---
# Summary

The user executed a shell loop to inspect specific process IDs using ps and lsof. This was done to debug or monitor the activity of git-lfs filter-processes within the OpenWarp project directory.

## Facts
- Two git-lfs filter-process instances are running (PIDs 41626 and 6721).
- Both processes are operating within the directory /Users/davec/Desktop/OpenWarp.
- Process 6721 has been running for approximately 27 minutes.
- Processes are heavily utilizing pipes for I/O communication.

## Concepts
- git-lfs
- process monitoring
- lsof
- filter-process

## Files
- `/Users/davec/Desktop/OpenWarp`

_Importance: 3 · Confidence: 1_
