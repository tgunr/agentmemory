---
type: CommandRun
title: Queried BetterTouchTool AI function library SQLite database
description: Inspected schema, row count, and matching function names in function_library.sqlite
resource: agentmemory://observation/obs_mwcmp1hs_8d8124671fe7
tags: ["SQLite database", "BetterTouchTool AI function library", "function_library.sqlite", "commandrun"]
timestamp: 2026-11-11T21:25:58.860355+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 3
confidence: 1
---
# Summary

Ran sqlite3 commands against the BetterTouchTool AI function library to inspect its schema and contents. The database contains 265 functions; a name-pattern search returned only getKeyboardTriggerDetails and getModifierKeys. This was exploratory reconnaissance of the BTT AI function store.

## Facts
- Database located at ~/Library/Application Support/BetterTouchTool/AI/function_library.sqlite
- Table function_library has columns: id, name, script, description, tags, created_at, last_used_at, use_count, script_hash
- Library contains 265 functions
- Query matching name like 'ai.%', '%key%', or '%config%' returned: getKeyboardTriggerDetails, getModifierKeys
- Command exit code 0, no errors

## Concepts
- SQLite database
- BetterTouchTool AI function library
- function_library.sqlite

## Files
- `/Users/davec/Library/Application Support/BetterTouchTool/AI/function_library.sqlite`

_Importance: 3 · Confidence: 1_
