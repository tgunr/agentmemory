---
type: Search
title: File search failed: path not found
description: search_files on cli_commands_dispatch.py
resource: agentmemory://observation/obs_mvwcm1t2_959a612c9b6b
tags: ["file search", "path not found", "search"]
timestamp: 2026-10-31T11:59:24.323211+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 2
confidence: 1
---
# Summary

Attempted to search for command dispatch patterns in cli_commands_dispatch.py, but the file does not exist at the given path, so no results were returned.

## Facts
- Searched path /Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_dispatch.py
- Pattern: _SLASH_DISPATCH|getattr\\(self, method_name|not a command
- Result: total_count 0, error "Path not found"

## Concepts
- file search
- path not found

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_dispatch.py`

_Importance: 2 · Confidence: 1_
