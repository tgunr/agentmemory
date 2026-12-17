---
type: CommandRun
title: Trace tui_gateway.entry usage and terminal config
description: Investigating component spawning and default terminal settings
resource: agentmemory://observation/obs_mtk36ldm_7671ac1c3fae
tags: ["tui_gateway.entry", "MCP discovery", "terminal backend configuration", "graceful degradation", "commandrun"]
timestamp: 2026-09-02T12:42:47.862381+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

The command traces where tui_gateway.entry is invoked within the Hermes CLI codebase and inspects the default terminal configuration. It reveals that the entry point is primarily managed by the web server and MCP startup processes to handle TUI and gateway mirroring.

## Facts
- tui_gateway.entry is referenced in main.py, mcp_startup.py, web_server.py, and tools/mcp_tool.py
- web_server.py spawns tui_gateway.entry to mirror dispatcher emits
- gatewayClient spawns its own tui_gateway.entry
- terminal default config includes backend: local, modal_mode: auto, and degraded_mode: warn

## Concepts
- tui_gateway.entry
- MCP discovery
- terminal backend configuration
- graceful degradation

## Files
- `hermes_cli/main.py`
- `hermes_cli/mcp_startup.py`
- `hermes_cli/web_server.py`
- `tools/mcp_tool.py`
- `hermes_cli/config_defaults.py`

_Importance: 5 · Confidence: 1_
