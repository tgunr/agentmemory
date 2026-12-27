---
type: CommandRun
title: Analyzed MCP tool usage from Hermes state database
description: Ran Python script against ~/.hermes/state.db to count MCP tool names in tool_search/tool_call messages
resource: agentmemory://observation/obs_mxz1zt1o_1914ce711acf
tags: ["MCP tools", "SQLite database query", "tool usage analytics", "~/.hermes/state.db", "commandrun"]
timestamp: 2026-12-22T18:44:53.580348+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A Python script queried the Hermes state database to tally MCP tool names appearing in tool_search and tool_call message contents. Cloudflare MCP tools dominate usage with 345 occurrences, followed by iMCP and agentmemory. The command succeeded and revealed the distribution of MCP tools used across the agent's message history.

## Facts
- Command executed in ~/.hermes against state.db SQLite database
- Query targeted messages table where tool_name in ('tool_search','tool_call'), returning 252 rows
- Top MCP tools by count: cloudflare (345), iMCP (83), agentmemory (63), mcp_router (27), apple_mcp (23)
- Other notable tools: BTT (20), comfyui (19), NextCloud (14), zen (3)
- Script extracted names via regex patterns mcp__[...] and mcp_mcp_router_[...]
- Command exited with code 0, no error, duration 768ms
- Execution was auto-approved via a previously saved 'always' approval after being flagged for heredoc script execution

## Concepts
- MCP tools
- SQLite database query
- tool usage analytics
- ~/.hermes/state.db

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
