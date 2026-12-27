---
type: CommandRun
title: Diagnosed AgentMemory viewer config fatal error
description: Terminal inspection of agentmemory.log and worker-compose.yaml env vars
resource: agentmemory://observation/obs_mxu6wlcm_42fc829ee3db
tags: ["AgentMemory viewer configuration", "VIEWER_ALLOWED_HOSTS", "compose environment variables", "non-loopback host binding", "commandrun"]
timestamp: 2026-12-19T09:03:30.838261+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

Ran a terminal diagnostic to tail the latest AgentMemory log and inspect viewer-related env vars in the compose file. The viewer failed to start with ViewerConfigError because AGENTMEMORY_VIEWER_HOST is bound to 0.0.0.0 (non-loopback), which requires VIEWER_ALLOWED_HOSTS to explicitly list trusted Host headers. The compose yaml sets the host and data dir but does not set VIEWER_ALLOWED_HOSTS, explaining the startup failure.

## Facts
- Log file: /home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/agentmemory.log
- Fatal error: ViewerConfigError — AGENTMEMORY_VIEWER_HOST=0.0.0.0 requires VIEWER_ALLOWED_HOSTS because non-loopback viewer binds only trust explicit Host headers
- Error stack: startViewerServer at file:///opt/mcp/agentmemory/dist/index.mjs:25908:54
- Compose env: AGENTMEMORY_VIEWER_HOST='0.0.0.0', AGENTMEMORY_DATA_DIR='/home/davec/data/agentmemory', III_VIEWER_PORT='3113'
- Missing required env var: VIEWER_ALLOWED_HOSTS (comma-separated trusted Host headers)
- Command exit code 0; task id local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e

## Concepts
- AgentMemory viewer configuration
- VIEWER_ALLOWED_HOSTS
- compose environment variables
- non-loopback host binding

## Files
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/agentmemory.log`
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`

_Importance: 5 · Confidence: 1_
