---
type: Search
title: SessionDB usage found across 7 Python files
description: Searched for hermes_state SessionDB imports and instantiations
resource: agentmemory://observation/obs_mti6ctjo_b5dbba0a03ac
tags: ["SessionDB database access", "hermes_state module", "_BoundedCronSessionDB wrapper", "search"]
timestamp: 2026-09-01T04:36:04.881642+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 5
confidence: 1
---
# Summary

A search across the hermes-agent codebase found SessionDB imported from hermes_state and instantiated in 7 Python files. The database is used in plugin APIs, MCP serving, cron scheduling, TUI gateway session/profile methods, conversation compression, and delegate tooling. Several locations pass explicit db_path to profile state.db files, while scheduler.py wraps SessionDB in a _BoundedCronSessionDB.

## Facts
- Total 20 matches across 7 files matching SessionDB import or instantiation patterns
- Files using SessionDB: plugin_api.py, mcp_serve.py, scheduler.py, methods_session.py, methods_profiles.py, conversation_compression.py, delegate_tool.py
- scheduler.py uses _BoundedCronSessionDB wrapping SessionDB at line 6783
- methods_session.py and methods_profiles.py instantiate SessionDB with db_path parameter pointing to profile state.db
- delegate_tool.py comments note bare SessionDB() writes and per-profile handles exist in tui_gateway

## Concepts
- SessionDB database access
- hermes_state module
- _BoundedCronSessionDB wrapper

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/hermes-achievements/dashboard/plugin_api.py`
- `/Users/davec/.hermes/hermes-agent/mcp_serve.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_profiles.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/tools/delegate_tool.py`

_Importance: 5 · Confidence: 1_
