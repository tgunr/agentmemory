---
type: FileRead
title: Read methods_tools.py
description: Examining tool and MCP JSON-RPC handler implementation
resource: agentmemory://observation/obs_mto4m5bh_c918a28ace53
tags: ["MCP JSON-RPC", "module binding", "global state management", "namespace collision avoidance", "fileread"]
timestamp: 2026-09-05T08:33:57.867672+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 5
confidence: 1
---
# Summary

The agent is inspecting the core tool definition file to understand how tool bodies interact with server globals. This reveals the binding mechanism used to make server-side state available to tool implementations.

## Facts
- File contains tools, system slash insights, rollback, plugins, cron, and skills.
- Implements MCP JSON-RPC handlers.
- Uses ``method_ctx.bind_module`` to rebound onto server.py globals at install time.
- Tool bodies reference server globals (e.g., ``_ok``, ``_err``, ``_sessions``) directly.
- Naming constraints exist to avoid collisions with server.py prefixes (``_cmd_``, ``_toolset_``, ``_mcp_``).

## Concepts
- MCP JSON-RPC
- module binding
- global state management
- namespace collision avoidance

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
