---
type: CommandRun
title: Check port 3111 status
description: Verifying if a process is listening on TCP port 3111
resource: agentmemory://observation/obs_mw7v4zvm_c997c6eb8e59
tags: ["network port monitoring", "lsof", "TCP LISTEN state", "commandrun"]
timestamp: 2026-11-08T13:23:29.311854+00:00
source: agentmemory
session_id: local-d7529da8b7ba4d2b4210bb8dfe5194bfbb17d484bdc6009a8de04f3b97092d92
importance: 2
confidence: 1
---
# Summary

The command checked for active services on TCP port 3111. It identified that the 'iii' process (PID 2853) is currently listening on this port.

## Facts
- Port 3111 is currently in LISTEN state
- The process 'iii' with PID 2853 is using the port
- The user running the process is 'davec'

## Concepts
- network port monitoring
- lsof
- TCP LISTEN state

_Importance: 2 · Confidence: 1_
