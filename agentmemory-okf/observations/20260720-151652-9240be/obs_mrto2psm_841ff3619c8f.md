---
type: CommandRun
title: Inspect running agentmemory/iii processes and data dir
description: Diagnostic check of active memory server, iii engine, and stored data
resource: agentmemory://observation/obs_mrto2psm_841ff3619c8f
tags: ["agentmemory runtime", "iii engine", "MCP stdio wrapper", "process inspection", "commandrun"]
timestamp: 2026-07-20T20:18:09.810586+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

A diagnostic command enumerated running processes and the agentmemory data directory. The iii engine, agentmemory server, openclaw gateway, and several MCP wrappers are all active, indicating the memory stack is running. The top-level agentmemory.db appears empty (0 bytes), suggesting state may live under the data/ subdirectory; output was truncated before the find results.

## Facts
- iii engine running as /Users/davec/.local/bin/iii --config /Volumes/AI/agentmemory/iii-config.yaml (PID 96877)
- agentmemory server running as node dist/index.mjs (PID 1893)
- openclaw gateway running on port 18789 (PID 17508)
- Multiple agentmemory-mcp instances active via /opt/homebrew/bin and npm exec @agentmemory/mcp
- Data directory /Users/davec/data/agentmemory/ contains agentmemory.db (0 bytes), a data/ subdirectory, and additional entries not fully shown due to truncation
- Several mcp_stdio_watchdog wrappers (hermes and venv python) managing agentmemory-mcp stdio processes

## Concepts
- agentmemory runtime
- iii engine
- MCP stdio wrapper
- process inspection

## Files
- `/Volumes/AI/agentmemory/iii-config.yaml`
- `/Users/davec/data/agentmemory/agentmemory.db`

_Importance: 3 · Confidence: 1_
