---
type: CommandRun
title: Queried BTT AI function library names from SQLite database
description: Listed function names from function_library.sqlite ordered by name
resource: agentmemory://observation/obs_mwcmpfi1_34f384dcc383
tags: ["SQLite database query", "BetterTouchTool AI function library", "BTT MCP server functions", "commandrun"]
timestamp: 2026-11-11T21:26:17.011650+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 4
confidence: 1
---
# Summary

A terminal command queried the BetterTouchTool AI function library SQLite database to list all function names ordered alphabetically. The output reveals 60 function names covering system checks, USB device info, clipboard operations, dark mode triggers, and plugin management. Duplicates in the output suggest some functions are registered multiple times in the library.

## Facts
- Command ran: sqlite3 function_library.sqlite "select name from function_library order by name;" | head -60
- Database located at ~/Library/Application Support/BetterTouchTool/AI/function_library.sqlite
- Output includes function names such as background_get_window_state, checkAppBundleForPlugins, fetchDocsPage, getUSBSpeed, checkSelectedText
- Many function names appear multiple times in output (e.g., background_scroll x3, getUSBSpeed x14)
- Command exited with code 0 and no error

## Concepts
- SQLite database query
- BetterTouchTool AI function library
- BTT MCP server functions

## Files
- `~/Library/Application Support/BetterTouchTool/AI/function_library.sqlite`

_Importance: 4 · Confidence: 1_
