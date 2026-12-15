---
type: CommandRun
title: Verify AgentMemory service status
description: Checking launchctl, process existence, and port listening status
resource: agentmemory://observation/obs_mx1mm2vd_d1175e585ab5
tags: ["service monitoring", "process management", "network socket status", "launchctl", "commandrun"]
timestamp: 2026-11-29T09:17:55.081011+00:00
source: agentmemory
session_id: local-2be8cfa5fb3975984360599ea8bd562c4e9e0f7354021126703b7b49296fbffa
importance: 3
confidence: 1
---
# Summary

The command was executed to verify if the AgentMemory worker and its associated service are running. The output confirms that the agentmemory service is active via launchctl, the node process is running, and port 3111 is listening.

## Facts
- launchctl shows agentmemory with PID 1438
- Process 'dist/index.mjs' is running with PID 4827
- Port 3111 is being listened to by PID 1438 (iii)

## Concepts
- service monitoring
- process management
- network socket status
- launchctl

## Files
- `dist/index.mjs`

_Importance: 3 · Confidence: 1_
