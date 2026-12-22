---
type: CommandRun
title: Investigated Hermes LevelDB storage and running gateway processes
description: Searched Hermes local storage for 'davec' references, workspace keys, and active Hermes gateway processes
resource: agentmemory://observation/obs_mtf5na7y_d4227652f0ba
tags: ["LevelDB key-value storage", "Hermes desktop application local storage", "MCP stdio watchdog process", "workspace configuration keys", "commandrun"]
timestamp: 2026-08-30T01:52:54.905120+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

Executed a terminal command to investigate Hermes application storage by searching LevelDB files for user 'davec' references and workspace-related keys, then checked running Hermes gateway processes. Found evidence of workspace configuration stored in LevelDB and active mcp_stdio_watchdog.py processes managing MCP servers including agentmemory standalone and context7-mcp.

## Facts
- Hermes application data is stored at ~/Library/Application Support/Hermes/Local Storage/leveldb/
- LevelDB files contain references to /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 and /Users/davec/MCP_Local/turboquant-mlx
- Workspace-related LevelDB keys include hermes.desktop.workspace-cwd, hermes.desktop.workspaceOrder, hermes.desktop.workspaceNodeOpen, hermes.desktop.workspaceParentOrder, hermes.desktop.agentsGroupedByWorkspace
- Hermes gateway watchdog processes running: PID 14500 (standalone.mjs from /Users/davec/MCP_Local/agentmemory/dist) and PID 14501 (@upstash/context7-mcp via npx)
- AGENTMEMORY_URL=http://localhost:3111 is set in the watchdog process environment
- projects.db system-wide search was attempted but output was truncated before completion

## Concepts
- LevelDB key-value storage
- Hermes desktop application local storage
- MCP stdio watchdog process
- workspace configuration keys

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
