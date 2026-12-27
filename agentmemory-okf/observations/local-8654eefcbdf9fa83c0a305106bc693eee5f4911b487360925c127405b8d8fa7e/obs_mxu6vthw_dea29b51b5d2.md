---
type: CommandRun
title: Inspected agentmemory processes and compose directories
description: Terminal pgrep/ls command on /home/davec
resource: agentmemory://observation/obs_mxu6vthw_dea29b51b5d2
tags: ["Docker Compose", "process inspection", "agentmemory", "Node.js dist/index.mjs", "commandrun"]
timestamp: 2026-12-19T09:02:54.740189+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A terminal command checked for running agentmemory-related processes and listed compose data directories. It found an active compose worker, an engine process, and a Node.js dist/index.mjs process, along with multiple agentmemory data directory variants including .old and .migrated directories under /opt/mcp/agentmemory.

## Facts
- PID 2492488 running: iii:c:agentmemory-3111 compose --namespace agentmemory-3111 --up --file /home/davec/data/agentmemory/compose/worker-compose.yaml
- PID 2492553 running: iii:e:agentmemory-3111 --config /home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine-config.yaml
- PIDs 2506694/2506695 running /usr/bin/node dist/index.mjs
- Compose/data directories found: /home/davec/data/agentmemory, /opt/mcp/agentmemory/data.old, /opt/mcp/agentmemory/data.migrated, /opt/mcp/agentmemory/data
- Command exit code 0, no error, duration 344ms

## Concepts
- Docker Compose
- process inspection
- agentmemory
- Node.js dist/index.mjs

## Files
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine-config.yaml`
- `/opt/mcp/agentmemory/data`
- `/opt/mcp/agentmemory/data.old`
- `/opt/mcp/agentmemory/data.migrated`

_Importance: 5 · Confidence: 1_
