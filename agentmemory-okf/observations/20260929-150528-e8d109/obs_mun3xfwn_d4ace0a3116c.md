---
type: CommandRun
title: SQLite query retrieves session record from Hermes state database
description: queried /Users/davec/.hermes/state.db for session 20260929_150528_e8d109
resource: agentmemory://observation/obs_mun3xfwn_d4ace0a3116c
tags: ["SQLite database query", "Hermes session state tracking", "commandrun"]
timestamp: 2026-09-29T20:06:41.346601+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

A terminal command ran sqlite3 against the Hermes state database to fetch details for session 20260929_150528_e8d109. The query returned one row with 18 messages, 10 tool calls, source desktop, profile default, and title "Add projects to bottom bar". This confirms session metadata is stored and retrievable from the local SQLite database.

## Facts
- Database path: /Users/davec/.hermes/state.db
- Session ID: 20260929_150528_e8d109
- Source: desktop, profile_name: default
- Title: Add projects to bottom bar
- Started at: 2026-09-29 20:05:29
- Message count: 18, tool_call_count: 10
- chat_id and thread_id fields are empty/null
- Exit code: 0, no error

## Concepts
- SQLite database query
- Hermes session state tracking

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 2 · Confidence: 1_
