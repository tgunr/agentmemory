---
type: CommandRun
title: Check port 8000 listener
description: Identifying processes running on local port 8000
resource: agentmemory://observation/obs_mtbend4t_18ca7c74e346
tags: ["network port monitoring", "process identification", "lsof", "commandrun"]
timestamp: 2026-08-27T10:53:50.524151+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 3
confidence: 1
---
# Summary

The user ran commands to inspect port 8000 and find specific serve PIDs. A python process (PID 88060) is currently occupying port 8000, but it does not match the expected 'turboquant_mlx.serve' pattern.

## Facts
- Port 8000 is being listened to on 127.0.0.1
- The process listening on port 8000 is python3.1 with PID 88060
- No processes matching 'turboquant_mlx.serve' were found via ps

## Concepts
- network port monitoring
- process identification
- lsof

_Importance: 3 · Confidence: 1_
