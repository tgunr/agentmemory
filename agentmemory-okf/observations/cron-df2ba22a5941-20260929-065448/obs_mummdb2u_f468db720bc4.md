---
type: CommandRun
title: Verify AM REST worker status
description: Checking process and launchd service for port 3111
resource: agentmemory://observation/obs_mummdb2u_f468db720bc4
tags: ["TCP listening port", "launchd", "agentmemory", "commandrun"]
timestamp: 2026-09-29T11:55:08.500225+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260929_065448
importance: 3
confidence: 1
---
# Summary

The command verified that the AgentMemory REST worker is active and bound to port 3111. It also confirmed that the service is correctly managed by launchd under the label com.github.agentmemory.

## Facts
- Process 'iii' is listening on 127.0.0.1:3111
- PID for the process is 6730
- The launchd job 'com.github.agentmemory' is running with PID 6730

## Concepts
- TCP listening port
- launchd
- agentmemory

_Importance: 3 · Confidence: 1_
