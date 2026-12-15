---
type: CommandRun
title: Verify AgentMemory REST worker status
description: Checking port, launchd agent, and worker process
resource: agentmemory://observation/obs_mu59ch7c_ca7f6c56c358
tags: ["process monitoring", "launchd", "Node.js runtime", "network listener", "commandrun"]
timestamp: 2026-09-17T08:18:29.781962+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260917_031752
importance: 3
confidence: 1
---
# Summary

The command confirmed that the AgentMemory REST service is active. The port 3111 listener, the launchd agent, and the Node.js worker process are all running as expected.

## Facts
- Port 3111 is being listened to by PID 9508 (iii) on 127.0.0.1
- launchd entry 'com.github.agentmemory' is present with PID 9508
- The worker process 'node dist/index.mjs' is running with PID 19410

## Concepts
- process monitoring
- launchd
- Node.js runtime
- network listener

## Files
- `dist/index.mjs`

_Importance: 3 · Confidence: 1_
