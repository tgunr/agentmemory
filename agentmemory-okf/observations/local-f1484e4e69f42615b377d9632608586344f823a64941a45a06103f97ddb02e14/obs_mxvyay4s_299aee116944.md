---
type: CommandRun
title: Agent memory tunnel health check via terminal
description: Verified launchd tunnel, listeners, livez endpoint, and observer log
resource: agentmemory://observation/obs_mxvyay4s_299aee116944
tags: ["agentmemory tunnel", "launchctl service health check", "lsof TCP listeners", "livez health endpoint", "observer debug log", "commandrun"]
timestamp: 2026-12-20T14:38:16.396225+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic terminal command to confirm the agent memory tunnel is healthy: launchd service is running with ssh listening on ports 3111 and 3113, the /agentmemory/livez endpoint returns ok, and the observer debug log records successful observations and plugin registration.

## Facts
- Service com.davec.agentmemory-tunnel state = running, pid = 12326, last exit code = never exited
- TCP listeners on 127.0.0.1:3111 and 127.0.0.1:3113 owned by ssh process 12326
- No iii --config process running
- GET http://127.0.0.1:3111/agentmemory/livez returned {"service":"agentmemory","status":"ok","viewerPort":3113,"viewerSkipped":false}
- Observer log shows Observation success: 201 and Plugin registered successfully!
- Command executed via hermes_tools terminal, exit_code 0, duration 0.35s

## Concepts
- agentmemory tunnel
- launchctl service health check
- lsof TCP listeners
- livez health endpoint
- observer debug log

## Files
- `~/.hermes/agentmemory_observer_debug.log`

_Importance: 5 · Confidence: 1_
