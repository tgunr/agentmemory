---
type: CommandRun
title: AgentMemory service health and session check
description: Verified livez endpoint, worker process, and recent AM sessions
resource: agentmemory://observation/obs_muurkogi_920c312e389c
tags: ["service health check", "session management", "agent memory", "commandrun"]
timestamp: 2026-10-05T04:42:59.920873+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

The command verified the AgentMemory service health by querying the livez endpoint, confirming the worker process, and listing the 8 most recent sessions out of 2932 total. The service is operational with status ok, vector size 2081, and the worker is running as PID 41804. The most recent session was updated just seconds before the check, indicating active operation.

## Facts
- livez endpoint returned status ok, vector size 2081, viewer port 3113, viewerSkipped false
- Worker process PID 41804 running node dist/index.mjs
- Total AM sessions: 2932
- Most recent session 20261004_225025_0a04a6: active, 94 observations, updated 2026-10-05T04:42:47.225Z
- Command required user approval due to HIGH security scan for piping curl output directly to python3 interpreter
- Secret loaded from ~/.agentmemory/.env AGENTMEMORY_SECRET for Authorization Bearer header

## Concepts
- service health check
- session management
- agent memory

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
