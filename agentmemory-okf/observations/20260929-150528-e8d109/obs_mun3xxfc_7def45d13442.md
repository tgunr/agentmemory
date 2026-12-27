---
type: CommandRun
title: SQLite query on Hermes state database for message inspection
description: Examined message lengths and tool usage in session 20260929_150528_e8d109
resource: agentmemory://observation/obs_mun3xxfc_7def45d13442
tags: ["SQLite database query", "message history inspection", "tool call logging", "commandrun"]
timestamp: 2026-09-29T20:07:04.052699+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

A SQLite diagnostic query was executed against the Hermes state database to inspect message history for a specific session. The query revealed the distribution of user, assistant, and tool messages along with their content sizes, showing active use of multiple tools including terminal, skill_view, session_search, search_files, and execute_code. All API content and metadata fields were empty, suggesting the data resides primarily in the content column.

## Facts
- Database path: /Users/davec/.hermes/state.db
- Session ID: 20260929_150528_e8d109
- Query selected id, role, tool_name, content length, api_content length, display_metadata length ordered by timestamp
- Returned 24 rows with message IDs from 141459 to 141517
- Roles present: user (1), assistant (11), tool (12)
- Tools invoked: session_search, skill_view (2 calls), search_files, execute_code, terminal (7 calls)
- All api_content and display_metadata fields were empty/null
- Largest content was a terminal tool result with length 23247
- Exit code was 0 with no errors

## Concepts
- SQLite database query
- message history inspection
- tool call logging

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
