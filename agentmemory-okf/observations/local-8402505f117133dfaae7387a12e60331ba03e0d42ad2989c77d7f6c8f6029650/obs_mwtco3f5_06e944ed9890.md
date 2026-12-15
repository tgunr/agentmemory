---
type: CommandRun
title: Restart AgentMemory Services
description: Full cleanup and restart of iii and agentmemory processes
resource: agentmemory://observation/obs_mwtco3f5_06e944ed9890
tags: ["service restart", "process management", "health check", "launchd", "commandrun"]
timestamp: 2026-11-23T14:17:23.533761+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

The user performed a hard reset of the AgentMemory background services. This involved killing stale processes, removing worker/PID state, and reloading the system agent to ensure a clean operational state.

## Facts
- Stopped existing 'iii --config' and 'dist/index.mjs' processes
- Cleaned up worker directories and PID files in ~/.iii and ~/.agentmemory
- Reloaded LaunchAgent: ~/Library/LaunchAgents/com.github.agentmemory.plist
- Verified service health via HTTP 200 on port 3111
- New PIDs: 28719 (iii), 29206 (node dist/index.mjs)

## Concepts
- service restart
- process management
- health check
- launchd

## Files
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `~/.iii/workers`
- `~/.agentmemory/iii.pid`
- `~/.agentmemory/iii-engine.pid`
- `~/.agentmemory/agentmemory-service.pid`

_Importance: 5 · Confidence: 1_
