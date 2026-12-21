---
type: CommandRun
title: Agent memory engine state inspection
description: Terminal command checked engine-state.json, PID files, and run directory
resource: agentmemory://observation/obs_mwutv1ec_5be01cbc0e41
tags: ["agent memory engine", "process management", "PID files", "commandrun"]
timestamp: 2026-11-24T15:06:27.156929+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

The terminal command inspected the agent memory engine configuration and runtime state. It revealed the engine runs in native mode with config at /Volumes/AI/agentmemory/iii-config.yaml and binary at /Users/davec/.local/bin/iii. The worker process (PID 84894) is active with a corresponding worker JSON file in ~/.iii/run/, but no iii-engine or service PID files exist.

## Facts
- Engine state kind: native
- Config path: /Volumes/AI/agentmemory/iii-config.yaml
- Binary path: /Users/davec/.local/bin/iii
- Worker PID: 84894
- No iii.pid, iii-engine.pid, or agentmemory-service.pid files found
- ~/.iii/run/ contains worker-84894-1.json

## Concepts
- agent memory engine
- process management
- PID files

## Files
- `~/.agentmemory/engine-state.json`
- `~/.agentmemory/worker.pid`
- `~/.iii/run/worker-84894-1.json`

_Importance: 4 · Confidence: 1_
