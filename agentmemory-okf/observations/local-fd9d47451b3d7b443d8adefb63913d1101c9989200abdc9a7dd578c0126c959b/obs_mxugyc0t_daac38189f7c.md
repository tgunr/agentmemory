---
type: CommandRun
title: Found workerEnvironment config in src/cli.ts
description: Searched /opt/mcp/agentmemory/src/cli.ts for workerEnvironment usage
resource: agentmemory://observation/obs_mxugyc0t_daac38189f7c
tags: ["worker environment configuration", "process.env inheritance", "CLI worker spawn options", "commandrun"]
timestamp: 2026-12-19T13:44:48.221133+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal grep located the workerEnvironment assignment in the agentmemory CLI source. Line 1260 passes process.env directly as the worker environment, alongside other worker spawn options like cwd, state backend, and optional Redis URL. This reveals how the CLI configures the environment variables inherited by worker processes.

## Facts
- Command: grep -n 'workerEnvironment' -B 6 -A 3 src/cli.ts | head -40, exit code 0
- workerEnvironment is set to process.env at line 1260 in src/cli.ts
- Surrounding config includes homeDir, envFile, workerBinDir, cwd, stateBackend, redisUrl, disableRestartPolicy, startupTimeoutMs, linux flags
- redisUrl is conditionally included only when stateBackend is 'redis' and getRedisUrl() returns a value
- disableRestartPolicy reads AGENTMEMORY_DISABLE_COMPOSE_RESTART env var equals "1"

## Concepts
- worker environment configuration
- process.env inheritance
- CLI worker spawn options

## Files
- `/opt/mcp/agentmemory/src/cli.ts`

_Importance: 5 · Confidence: 1_
