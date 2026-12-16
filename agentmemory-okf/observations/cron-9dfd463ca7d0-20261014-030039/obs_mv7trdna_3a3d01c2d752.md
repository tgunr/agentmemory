---
type: CommandRun
title: Check port 3111 usage
description: Investigating process listening on port 3111
resource: agentmemory://observation/obs_mv7trdna_3a3d01c2d752
tags: ["port monitoring", "lsof", "network sockets", "commandrun"]
timestamp: 2026-10-14T08:05:12.016582+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261014_030039
importance: 3
confidence: 1
---
# Summary

The user ran lsof to identify which process is occupying port 3111. The command identified PID 82302 (iii) as the listener.

## Facts
- Port 3111 is being used by a process named 'iii'
- Process ID (PID) is 82302
- The process is listening on IPv4 *:wsynch

## Concepts
- port monitoring
- lsof
- network sockets

_Importance: 3 · Confidence: 1_
