---
type: CommandRun
title: Queried Hermes state.db for non-error tool_call/describe rows and MCP usage counts
description: SQLite inspection of ~/.hermes/state.db messages table
resource: agentmemory://observation/obs_mxz2g8fx_bfc1ba7978a6
tags: ["SQLite state inspection", "MCP tool usage analytics", "Hermes agent state.db", "commandrun"]
timestamp: 2026-12-22T18:57:40.029413+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 3
confidence: 1
---
# Summary

A Python script queried the Hermes state.db messages table to summarize non-error tool_call/tool_describe results and count MCP server mentions. Results show heavy use of calendar/event tools (iMCP, NextCloud) plus session_search and desktop_project, with NextCloud as the most-mentioned MCP server.

## Facts
- 289 non-error tool_call/tool_describe results aggregated in state.db
- Most common tool descriptions: mcp__iMCP__events_fetch (45), mcp__NextCloud__calendar_list_events (27), mcp__NextCloud__calendar_list_calendars (21), session_search (19), desktop_project (18)
- MCP names mentioned in tool_call rows: NextCloud (14), iMCP (10), apple_mcp (7), desktop_commander (1), cloudflare (1)
- Command executed via heredoc Python script and auto-approved by saved 'always' approval

## Concepts
- SQLite state inspection
- MCP tool usage analytics
- Hermes agent state.db

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
