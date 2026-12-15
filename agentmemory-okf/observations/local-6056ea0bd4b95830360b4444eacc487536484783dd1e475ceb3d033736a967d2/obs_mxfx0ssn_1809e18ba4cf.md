---
type: CommandRun
title: Verify AgentMemory service and network status
description: Checking process status, port 3111, and script existence
resource: agentmemory://observation/obs_mxfx0ssn_1809e18ba4cf
tags: ["process monitoring", "network port status", "launchctl", "AgentMemory", "commandrun"]
timestamp: 2026-12-09T09:18:04.487766+00:00
source: agentmemory
session_id: local-6056ea0bd4b95830360b4444eacc487536484783dd1e475ceb3d033736a967d2
importance: 3
confidence: 1
---
# Summary

The agent executed a diagnostic command to verify the health of the AgentMemory service. The checks confirm that the agent process is running, the required port is listening, and the nightly index script is available.

## Facts
- launchctl shows com.github.agentmemory and com.davec.agentmemory-logrotate are loaded
- Process 'dist/index.mjs' is running with PID 7014
- Port 3111 is actively listening on 127.0.0.1, managed by PID 1971 (iii)
- Script /Users/davec/.hermes/scripts/nightly_okf_index.sh exists and is executable

## Concepts
- process monitoring
- network port status
- launchctl
- AgentMemory

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 3 · Confidence: 1_
