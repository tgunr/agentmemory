---
type: FileRead
title: Read methods_tools.py handler module header
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py (lines 1-15 of 1410)
resource: agentmemory://observation/obs_mto6ncnw_b7040ba21884
tags: ["JSON-RPC handler registry", "method binding", "Python module globals", "fileread"]
timestamp: 2026-09-05T09:30:53.273238+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Read the first 15 lines of methods_tools.py, which registers slash/tool/MCP JSON-RPC handlers. The module binds into server.py globals at install time and uses a HandlerRegistry to expose method/profile_scoped decorators, with naming conventions to prevent collisions with server.py helpers.

## Facts
- File defines JSON-RPC handlers for tools/system/slash/insights/rollback/plugins/cron/skills/MCP
- Rebinds onto server.py globals at install time via method_ctx.bind_module so bodies reference server globals bare (_ok, _err, _sessions)
- Helper names must avoid colliding with server.py (_cmd_, _toolset_, _mcp_ prefixes)
- Imports HandlerRegistry and bind_module from .method_ctx; creates _registry and exposes method and profile_scoped decorators
- File is 1410 lines, 70343 bytes; read was truncated at line 15

## Concepts
- JSON-RPC handler registry
- method binding
- Python module globals

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
