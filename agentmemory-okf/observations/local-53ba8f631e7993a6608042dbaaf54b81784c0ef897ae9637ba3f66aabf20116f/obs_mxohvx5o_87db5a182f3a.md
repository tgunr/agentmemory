---
type: discovery
title: Desktop and Local Directory Exploration
description: Scanning Desktop, MCP_Local, data, and jo directories
resource: agentmemory://observation/obs_mxohvx5o_87db5a182f3a
tags: ["filesystem structure", "directory traversal", "disk usage", "discovery"]
timestamp: 2026-12-15T09:24:18.204478+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 3
confidence: 1
---
# Summary

The system executed a diagnostic command to list contents and sizes of key user directories. This provides a high-level overview of the local filesystem structure and identifies major storage consumers like OpenWarp and PrusaSlicer.

## Facts
- Desktop contains large directories: OpenWarp (114G) and PrusaSlicer (32G).
- ~/MCP_Local contains directories: agentmemory, docmost-mcp, hermes-webui-desktop-companion, logs, mcp-ollama-router, turboquant-mlx, turboquant-mlx-work, zen-mcp-server.
- ~/data contains: agentmemory, claude-export, consolidated-okf, grok-archive, hermes-okf, kilo-okf, state_store.db, stream_store.
- ~/jo contains various config files (config.yaml), assets, backups, and swift files (audio_devices.swift, check_default_output.swift).

## Concepts
- filesystem structure
- directory traversal
- disk usage

## Files
- `~/Desktop`
- `~/MCP_Local`
- `~/data`
- `~/jo`

_Importance: 3 · Confidence: 1_
