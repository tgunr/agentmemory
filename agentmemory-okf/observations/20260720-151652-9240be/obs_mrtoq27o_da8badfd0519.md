---
type: CommandRun
title: Inspect worker process and agent memory directories
description: Ran diagnostic command to check worker args, config files, and boot logs
resource: agentmemory://observation/obs_mrtoq27o_da8badfd0519
tags: ["Node.js worker process", "agent memory storage", "environment configuration", "boot logging", "commandrun"]
timestamp: 2026-07-20T20:36:18.993105+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

Investigated the running agent memory worker by checking its process arguments and listing relevant data directories. The worker is running `node dist/index.mjs`. Agent memory state lives under `/Users/davec/data/agentmemory/` (empty SQLite databases) and `~/.agentmemory/` (env files, PID file, session state). A search for a boot log printing `Provider:` under `/Volumes/AI/agentmemory/` returned no log file.

## Facts
- Worker PID 1893 runs `node dist/index.mjs`
- `/Users/davec/data/agentmemory/` contains empty agentmemory.db, state_store.db, and data directory
- `~/.agentmemory/` contains .env, .env.bak, agentmemory-service.pid, current-session, engine-state.json, data/, and backups/
- No log file found at `/Volumes/AI/agentmemory/` matching `*.log` maxdepth 2
- Command exit code was 0 with no errors

## Concepts
- Node.js worker process
- agent memory storage
- environment configuration
- boot logging

## Files
- `/Users/davec/data/agentmemory/`
- `~/.agentmemory/`
- `/Volumes/AI/agentmemory/`
- `node dist/index.mjs`

_Importance: 4 · Confidence: 1_
