---
type: CommandRun
title: Check port 3111 status
description: Investigating active processes on port 3111
resource: agentmemory://observation/obs_mu2efc0r_7f2ac13b087c
tags: ["network port monitoring", "TCP listen state", "lsof", "commandrun"]
timestamp: 2026-09-15T08:17:22.580381+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260915_031704
importance: 3
confidence: 1
---
# Summary

The command checked for any service listening on TCP port 3111. It identified that the process 'iii' (PID 13050) is occupying the port, which is relevant for determining service availability or port conflicts.

## Facts
- Port 3111 is currently in LISTEN state
- Process 'iii' with PID 13050 is listening on 127.0.0.1:3111
- Process owner is 'davec'

## Concepts
- network port monitoring
- TCP listen state
- lsof

_Importance: 3 · Confidence: 1_
