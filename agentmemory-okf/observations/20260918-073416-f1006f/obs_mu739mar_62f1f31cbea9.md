---
type: CommandRun
title: tool_search executed for session history and skill curator queries
description: Post-tool-call hook capturing search results and available MCP sources
resource: agentmemory://observation/obs_mu739mar_62f1f31cbea9
tags: ["tool_search", "session search", "FTS5 full-text search", "MCP servers", "skill curator", "commandrun"]
timestamp: 2026-09-18T15:03:51.073923+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Ran tool_search to find capabilities around session search history and skill curator delete. The session query returned relevant tools including session_search and several mcp__desktop_commander/mcp__agentmemory tools. The skill curator query had no matches, but the system returned 271 available tools across sources like redmine (90), agentmemory (53), desktop-commander (18), and others, with a hint to retry using a service name plus concrete action.

## Facts
- Tool: tool_search with queries ["session search history", "skill curator adopt delete"]
- Query "session search history" matched: session_search, mcp__desktop_commander__get_recent_tool_calls, mcp__agentmemory__memory_file_history, mcp__docmost__update_page, mcp__desktop_commander__get_config
- Query "skill curator adopt delete" returned no lexical matches
- 271 total available tools across connected sources
- session_search uses FTS5 full-text search with four shapes: query (discovery), session_id + around_message_id (scroll), session_id alone (read whole session), no args (browse recent)
- Hint advises retrying tool_search with service name plus concrete action/object before concluding capability unavailable
- Timestamp: 2026-09-18T15:03:51.073923+00:00

## Concepts
- tool_search
- session search
- FTS5 full-text search
- MCP servers
- skill curator

## Files
- `session_search`

_Importance: 5 · Confidence: 1_
