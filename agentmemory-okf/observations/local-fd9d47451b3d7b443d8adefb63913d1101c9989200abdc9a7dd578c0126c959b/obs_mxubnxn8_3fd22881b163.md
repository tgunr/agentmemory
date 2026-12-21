---
type: discovery
title: Agentmemory launchd, ports, secrets, and shim process inspection
description: Diagnostic command checked launchd state, listening ports, secret env sources, and standalone.mjs processes
resource: agentmemory://observation/obs_mxubnxn8_3fd22881b163
tags: ["launchd", "LaunchAgents", "agentmemory", "local port listeners", "environment secrets", "MCP shim processes", "discovery"]
timestamp: 2026-12-19T11:16:44.948770+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

The diagnostic command inspected the agentmemory setup on macOS: the LaunchAgent plist is disabled and no launchd job is loaded, while services are listening on localhost ports 3111 and 3113 and multiple standalone.mjs shim processes are running. The secret AGENTMEMORY_SECRET is configured in both Hermes and agentmemory env files. This clarifies current runtime topology versus the disabled launchd configuration.

## Facts
- LaunchAgents contains only a disabled plist: com.github.agentmemory.plist.disabled-20261219T013907
- No agentmemory jobs are listed by launchctl
- Port 3111 is LISTEN on 127.0.0.1 by process "iii" (PID 62674)
- Port 3113 is LISTEN on 127.0.0.1 by node (PID 63273)
- AGENTMEMORY_SECRET is present in /Users/davec/.hermes/.env and /Users/davec/.agentmemory/.env
- Four node processes run /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs (PIDs 38220, 38229, 38295, 38474)
- lsof emitted smbfs TimeMachine mount warnings, so output may be incomplete

## Concepts
- launchd
- LaunchAgents
- agentmemory
- local port listeners
- environment secrets
- MCP shim processes

## Files
- `~/Library/LaunchAgents/com.github.agentmemory.plist.disabled-20261219T013907`
- `/Users/davec/.hermes/.env`
- `/Users/davec/.agentmemory/.env`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
