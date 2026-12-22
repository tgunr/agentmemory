---
type: Error
title: AgentMemory diagnostic script failed with list indexing TypeError
description: execute_code check of Hermes AgentMemory, OKF, session transfer, and MCP tools
resource: agentmemory://observation/obs_mtsvqspa_d0bd91fd37b8
tags: ["web_search response schema", "Python TypeError list indexing", "MCP troubleshooting", "AgentMemory", "OKF", "Hermes agent memory", "error"]
timestamp: 2026-09-08T16:24:29.128228+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 2
confidence: 1
---
# Summary

A diagnostic execute_code cell tried to check AgentMemory and related Hermes features by using web_search and search_files. It listed three MCP troubleshooting tools, then failed on a web_search result index before the remaining OKF and session checks could run. The crash indicates the assumed response structure was a string where a list index was expected.

## Facts
- The execute_code script imported hermes_tools web_search, terminal, and search_files and tried to verify AgentMemory and related Hermes features.
- It printed available MCP troubleshooting tools: macos-mcp-sandbox-troubleshooting, mcp-remote-setup, and mcp-troubleshooting.
- The AgentMemory availability check printed "Could not check AgentMemory" and the script then crashed while printing Agent memory.
- Execution failed with TypeError: list indices must be integers or slices, not str at cell line 25.
- The script had made 2 tool calls and ran for 38.04 seconds; the kernel was remote, not reused, and execution_count was 1.
- Planned or attempted checks included AgentMemory, agent memory, OKF, session transfer, mcp test, a skill named agentmemory-hermes-integration, OKF files, memory, agentmemory session, sessions, and OKF.

## Concepts
- web_search response schema
- Python TypeError list indexing
- MCP troubleshooting
- AgentMemory
- OKF
- Hermes agent memory

_Importance: 2 · Confidence: 1_
