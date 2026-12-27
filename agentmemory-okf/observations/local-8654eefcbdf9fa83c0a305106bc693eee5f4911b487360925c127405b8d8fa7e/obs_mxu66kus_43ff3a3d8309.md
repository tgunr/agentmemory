---
type: discovery
title: Viewer port 3113 and allowed-host config locations
description: Investigated viewer host/port references across compose, CLI, and env
resource: agentmemory://observation/obs_mxu66kus_43ff3a3d8309
tags: ["viewer configuration", "allowed hosts/origins", "III_VIEWER_PORT", "agentmemory env vars", "discovery"]
timestamp: 2026-12-19T08:43:17.140539+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

Explored where the viewer's port 3113 and allowed hosts are configured. The viewer port is set via III_VIEWER_PORT in worker-compose.yaml, with localhost/127.0.0.1 allowed origins, and additional overrides available through AGENTMEMORY_VIEWER_* env vars in cli.mjs and ~/.agentmemory/.env.

## Facts
- worker-compose.yaml line 94 sets III_VIEWER_PORT: '3113'
- worker-compose.yaml lines 51-53 allow 'http://localhost:3113' and 'http://127.0.0.1:3113'
- cli.mjs references env vars AGENTMEMORY_REST_HOST, AGENTMEMORY_VIEWER_HOST, AGENTMEMORY_VIEWER_URL, III_VIEWER_PORT, VIEWER_ALLOWED_HOSTS, VIEWER_ALLOWED_ORIGINS
- ~/.agentmemory/.env documents AGENTMEMORY_VIEWER_URL override and III_REST_PORT affecting viewer at +2

## Concepts
- viewer configuration
- allowed hosts/origins
- III_VIEWER_PORT
- agentmemory env vars

## Files
- `/opt/mcp/agentmemory/data/compose/worker-compose.yaml`
- `/opt/mcp/agentmemory/dist/cli.mjs`
- `/home/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
