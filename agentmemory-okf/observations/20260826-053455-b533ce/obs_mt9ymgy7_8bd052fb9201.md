---
type: Search
title: Searched slash_worker.py for slash command patterns
description: Post-tool-call search in Hermes TUI gateway
resource: agentmemory://observation/obs_mt9ymgy7_8bd052fb9201
tags: ["slash command parsing", "command normalization", "quick_commands", "search"]
timestamp: 2026-08-26T10:37:28.781145+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 4
confidence: 1
---
# Summary

A search was performed across the Hermes agent's TUI gateway slash_worker.py file looking for slash command placeholders ($1-$3), quick_commands, and command: references. The search returned 11 matches, revealing the _run() function that normalizes user input by stripping whitespace and ensuring commands start with "/", which is central to how slash commands are dispatched in this system.

## Facts
- Searched file: /Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py
- Pattern: \\$1|\\$2|\\$3|quick_commands|command:
- Total matches found: 11
- Match format: path-grouped with line numbers and content
- Relevant code shows _run() function handling commands, prepending "/" if missing (lines 93-98)
- Contains os._exit(0) call at line 88 in the same file

## Concepts
- slash command parsing
- command normalization
- quick_commands

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`

_Importance: 4 · Confidence: 1_
