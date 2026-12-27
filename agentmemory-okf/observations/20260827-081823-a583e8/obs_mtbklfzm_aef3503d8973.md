---
type: CommandRun
title: AgentMemory MCP server tool probe
description: Ran python3 am_tools_probe.py to list available tools
resource: agentmemory://observation/obs_mtbklfzm_aef3503d8973
tags: ["MCP server", "AgentMemory", "memory tools", "commandrun"]
timestamp: 2026-08-27T13:40:18.607381+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

A probe script was executed to inspect the AgentMemory MCP server running locally. The server returned protocol version 2024-11-05, identified itself as agentmemory v0.9.27, and exposed 7 memory management tools including recall, save, search, export, audit, and governance_delete. The command completed successfully with exit code 0.

## Facts
- Protocol version: 2024-11-05
- Server name: agentmemory, version: 0.9.27
- 7 tools available: memory_recall, memory_save, memory_sessions, memory_smart_search, memory_export, memory_audit, memory_governance_delete
- Command exit code: 0, no error

## Concepts
- MCP server
- AgentMemory
- memory tools

## Files
- `/tmp/am_tools_probe.py`

_Importance: 4 · Confidence: 1_
