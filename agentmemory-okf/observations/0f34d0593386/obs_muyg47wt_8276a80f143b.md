---
type: CommandRun
title: Verify agentmemory service status
description: Checking running processes and worker logs
resource: agentmemory://observation/obs_muyg47wt_8276a80f143b
tags: ["MCP (Model Context Protocol)", "Worker registration", "Runtime process monitoring", "iii runtime", "commandrun"]
timestamp: 2026-10-07T18:33:20.906572+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 4
confidence: 1
---
# Summary

The command verified that the iii runtime and the agentmemory worker are both active. Logs confirm successful worker registration and the availability of MCP protocol endpoints.

## Facts
- Process 'iii' is running with config /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- Worker 'node dist/index.mjs' is successfully running (PID 10341)
- Worker registered with ID: 240a21fd-6ced-41b0-ba65-ee57f97f43a9
- Viewer is accessible at http://localhost:3113
- MCP endpoints (tools, resources, prompts) are registered and operational

## Concepts
- MCP (Model Context Protocol)
- Worker registration
- Runtime process monitoring
- iii runtime

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `dist/index.mjs`
- `/tmp/agentmemory.stdout.log`

_Importance: 4 · Confidence: 1_
