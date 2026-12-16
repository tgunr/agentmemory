---
type: CommandRun
title: Investigate agentmemory process and launchd wrapper
description: Checking port 3111 and launchctl agent status
resource: agentmemory://observation/obs_mt6yxj3c_43641cebadaf
tags: ["launchd wrapper", "process monitoring", "environment variables", "iii-engine", "commandrun"]
timestamp: 2026-08-24T08:22:46.245452+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260824_031708
importance: 5
confidence: 1
---
# Summary

The user ran diagnostic commands to verify the running state of the agentmemory service. The output confirms that the 'iii' engine is active on port 3111 and reveals the environment configuration and execution path used by the launchd wrapper.

## Facts
- Process 'iii' (PID 76054) is listening on 127.0.0.1:3111
- launchctl lists 'com.github.agentmemory' as an agent
- The launchd-wrapper.sh sets AGENTMEMORY_DATA_DIR to /Users/davec/data/agentmemory
- The wrapper executes 'iii' using the config at /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- REDIS_URL is configured to redis://localhost:6379

## Concepts
- launchd wrapper
- process monitoring
- environment variables
- iii-engine

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 5 · Confidence: 1_
