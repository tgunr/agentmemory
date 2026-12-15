---
type: CommandRun
title: Check port 3111 status
description: Identifying process listening on TCP port 3111
resource: agentmemory://observation/obs_mutj9mb9_2333912bcd34
tags: ["network port monitoring", "lsof", "TCP LISTEN state", "commandrun"]
timestamp: 2026-10-04T08:02:40.817997+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261004_030009
importance: 3
confidence: 1
---
# Summary

The command was executed to identify which process is occupying port 3111. The output confirms that the process 'iii' (PID 41789) is listening on the local loopback address.

## Facts
- Port 3111 is currently in LISTEN state on 127.0.0.1
- Process 'iii' with PID 41789 is using the port
- User 'davec' owns the process

## Concepts
- network port monitoring
- lsof
- TCP LISTEN state

_Importance: 3 · Confidence: 1_
