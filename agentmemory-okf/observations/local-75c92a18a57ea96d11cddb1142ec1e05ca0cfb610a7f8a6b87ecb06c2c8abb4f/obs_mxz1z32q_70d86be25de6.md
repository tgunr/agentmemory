---
type: CommandRun
title: Inspected Hermes state.db for tool usage counts
description: Ran python3/sqlite3 heredoc against ~/.hermes/state.db messages table
resource: agentmemory://observation/obs_mxz1z32q_70d86be25de6
tags: ["sqlite3", "state database inspection", "MCP router tools", "tool_search", "tool calling", "heredoc script execution", "commandrun"]
timestamp: 2026-12-22T18:44:19.922322+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

The agent ran a Python/sqlite3 inspection script against the Hermes state database to examine message history and tool usage distribution. Results showed frequent tool_search calls, various MCP router tools (mcp_mcp_router_*), and a tool_describe error indicating browser_click is not deferrable. The heredoc command was flagged for script execution but auto-approved under a previously saved 'always' policy.

## Facts
- Command completed in 1157 ms with exit code 0 and no error
- Script connected to ~/.hermes/state.db and queried messages for tool_name in ('tool_call','tool_search','tool_describe') limit 5
- Output included tool_describe error: 'browser_click' is not a deferrable tool
- Output included tool_search entries for brave web search, video generation, comfyui generate_video, and mcp_mcp_router_* matches
- Grouped core tool name counts by tool_name where tool_name not like '%__%' ordered by count desc limit 30
- Command was flagged for script execution via heredoc and auto-approved by a saved 'always' user approval

## Concepts
- sqlite3
- state database inspection
- MCP router tools
- tool_search
- tool calling
- heredoc script execution

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
