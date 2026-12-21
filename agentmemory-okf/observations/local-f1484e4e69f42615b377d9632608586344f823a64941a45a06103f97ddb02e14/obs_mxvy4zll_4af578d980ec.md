---
type: CommandRun
title: Launched and verified agentmemory-tunnel LaunchAgent service
description: execute_code ran a Python script to bootstrap launchd service and check health endpoint
resource: agentmemory://observation/obs_mxvy4zll_4af578d980ec
tags: ["macOS launchd", "LaunchAgent", "launchctl bootstrap", "SSH port forwarding", "health check endpoint", "commandrun"]
timestamp: 2026-12-20T14:33:38.361244+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

A Python snippet used launchctl to boot-out (gracefully failed, no prior process) and then bootstrap the com.davec.agentmemory-tunnel LaunchAgent for the current GUI session. The service came up running as PID 12326, opened TCP port 3111 via ssh, and the /agentmemory/livez health endpoint returned status ok with viewer port 3113, confirming the tunnel service is operational.

## Facts
- Tool: execute_code, duration 3047 ms, exit code 0, no error
- LaunchAgent plist: ~/Library/LaunchAgents/com.davec.agentmemory-tunnel.plist
- launchctl bootout failed (3: No such process) — expected on first start
- launchctl bootstrap succeeded: state = running, pid = 12326, last exit code = (never exited), state = active
- Port 3111 LISTEN by ssh PID 12326 (user davec)
- GET http://127.0.0.1:3111/agentmemory/livez returned {"service":"agentmemory","status":"ok","viewerPort":3113,"viewerSkipped":false}

## Concepts
- macOS launchd
- LaunchAgent
- launchctl bootstrap
- SSH port forwarding
- health check endpoint

## Files
- `~/Library/LaunchAgents/com.davec.agentmemory-tunnel.plist`

_Importance: 5 · Confidence: 1_
