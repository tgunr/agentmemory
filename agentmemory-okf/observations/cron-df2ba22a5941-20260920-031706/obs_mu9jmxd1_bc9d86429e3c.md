---
type: CommandRun
title: Check port 3111 listening status
description: Verifying if process 'iii' is occupying port 3111
resource: agentmemory://observation/obs_mu9jmxd1_bc9d86429e3c
tags: ["network port monitoring", "TCP listening state", "lsof", "commandrun"]
timestamp: 2026-09-20T08:17:38.146401+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260920_031706
importance: 3
confidence: 1
---
# Summary

The command checked for any active services on TCP port 3111. It confirmed that a process named 'iii' is currently listening on that port, which is relevant for managing service availability or resolving port conflicts.

## Facts
- Port 3111 is currently in LISTEN state on 127.0.0.1
- The process 'iii' with PID 37424 is the owner of the port
- The process is running under user 'davec'

## Concepts
- network port monitoring
- TCP listening state
- lsof

_Importance: 3 · Confidence: 1_
