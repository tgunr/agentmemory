---
type: CommandRun
title: Verify AgentMemory service status and port binding
description: Checking launchd agent and TCP port 3111 availability
resource: agentmemory://observation/obs_mwunoqjp_899c596f5236
tags: ["launchctl", "service discovery", "port binding", "agentmemory", "commandrun"]
timestamp: 2026-11-24T12:13:35.461077+00:00
source: agentmemory
session_id: local-7314a00c2988fba0da8f160ade6ae1d17b7c087db49135ca96000c6c1d0e9228
importance: 3
confidence: 1
---
# Summary

The system checked if the AgentMemory background agent is registered in launchctl and if its designated communication port (3111) is open. Both checks confirmed the service is running and correctly bound to the local loopback address.

## Facts
- Launchctl shows agent `com.github.agentmemory` is running with PID 966.
- Port 3111 is actively listening on 127.0.0.1.
- The process listening on port 3111 is `iii` with PID 966.

## Concepts
- launchctl
- service discovery
- port binding
- agentmemory

_Importance: 3 · Confidence: 1_
