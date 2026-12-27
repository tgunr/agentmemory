---
type: CommandRun
title: MCP tool discovery references across codebase
description: grep search for MCP tool discovery in ~/.hermes/hermes-agent Python files
resource: agentmemory://observation/obs_mxma5nfj_46d7dd9cb13a
tags: ["MCP tool discovery", "MCP SDK integration", "背景MCP工具发现 (background MCP tool discovery)", "commandrun"]
timestamp: 2026-12-13T20:12:22.879115+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal grep mapped all MCP tool discovery touchpoints in the Hermes agent codebase. Discovery is invoked from CLI/TUI startup, gateway run/bootstrap, and per-profile sessions, with failure handling and executor-based execution to avoid blocking the event loop. This establishes the architectural surface area for MCP integration.

## Facts
- Command ran in ~/.hermes/hermes-agent with exit_code 0, duration 8890ms, no error
- MCP tool discovery references found in tools/mcp/manager.py:631 (MCP SDK not available skip)
- tools/schemas.py:38 notes MCP tool discovery used to run as module-level side effect
- hermes_cli/mcp_startup.py:144 and hermes_cli/main.py:2363,2646 log background MCP tool discovery failures at dashboard/CLI startup
- tui_gateway/entry.py:294 spawns discovery failure warning
- gateway/run.py:1746-1753 logs MCP tool discovery start/finish duration per profile
- gateway/run_bootstrap.py:860 runs MCP tool discovery in an executor to keep asyncio event loop responsive
- 30+ gateway/ files contain mcp references including session_discovery.py, run.py, run_bootstrap.py, platforms/, relay/

## Concepts
- MCP tool discovery
- MCP SDK integration
- 背景MCP工具发现 (background MCP tool discovery)

## Files
- `~/.hermes/hermes-agent/tools/mcp/manager.py`
- `~/.hermes/hermes-agent/tools/schemas.py`
- `~/.hermes/hermes-agent/hermes_cli/mcp_startup.py`
- `~/.hermes/hermes-agent/hermes_cli/main.py`
- `~/.hermes/hermes-agent/tui_gateway/entry.py`
- `~/.hermes/hermes-agent/gateway/run.py`
- `~/.hermes/hermes-agent/gateway/run_bootstrap.py`

_Importance: 4 · Confidence: 1_
