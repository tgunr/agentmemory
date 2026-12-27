---
type: CommandRun
title: Hermes state.db tool_call audit via SQLite
description: Python script queried ~/.hermes/state.db messages table for tool_call records
resource: agentmemory://observation/obs_mxz1zfqv_c74ba5ed2388
tags: ["SQLite state inspection", "tool_call auditing", "MCP deferrable tool error", "commandrun"]
timestamp: 2026-12-22T18:44:36.343728+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The agent ran a Python script against the Hermes SQLite state database to audit tool_call message records. It found 89 matching rows, but most (81) could not have their tool name extracted, remaining as None. A sample record revealed an MCP tool routing error stating that mcp__apple_mcp__calendars_list is not deferrable and should be called directly instead of via tool_call.

## Facts
- Executed python3 heredoc in /home/davec/.hermes, duration 780ms, exit code 0
- Queried messages where tool_name='tool_call', found 89 rows
- 81 of 89 rows had None tool_name because content could not be parsed as JSON
- Sample row error: mcp__apple_mcp__calendars_list is not a deferrable tool
- Command auto-approved via saved 'always' approval for script execution via heredoc

## Concepts
- SQLite state inspection
- tool_call auditing
- MCP deferrable tool error

## Files
- `~/.hermes/state.db`
- `/home/davec/.hermes`

_Importance: 5 · Confidence: 1_
