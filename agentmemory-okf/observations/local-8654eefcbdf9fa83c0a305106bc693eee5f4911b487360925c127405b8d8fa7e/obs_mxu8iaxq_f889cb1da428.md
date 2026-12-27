---
type: CommandRun
title: Search bundled agentmemory for data dir env var and inspect backup sizes
description: Command in /home/davec completed successfully
resource: agentmemory://observation/obs_mxu8iaxq_f889cb1da428
tags: ["environment variable search", "backup directory sizes", "commandrun"]
timestamp: 2026-12-19T09:48:23.390329+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 3
confidence: 1
---
# Summary

The bundled agentmemory files did not expose AGENTMEMORY_DATA_DIR references in the searched context, and the command then reported sizes for the active and backup data directories. This provides a quick check of possible migration state and storage footprint.

## Facts
- No AGENTMEMORY_DATA_DIR matches were printed from /opt/mcp/agentmemory/dist/index.mjs
- No AGENTMEMORY_DATA_DIR matches were printed from /opt/mcp/agentmemory/dist/standalone.mjs
- /opt/mcp/agentmemory/data is 302M
- /opt/mcp/agentmemory/data.migrated is 2.7M
- /opt/mcp/agentmemory/data.old is 4.4M

## Concepts
- environment variable search
- backup directory sizes

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`
- `/opt/mcp/agentmemory/dist/standalone.mjs`

_Importance: 3 · Confidence: 1_
