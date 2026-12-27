---
type: CommandRun
title: Searched slash_commands.py for command argument usage patterns
description: grep for get_command_args and related patterns in gateway/slash_commands.py
resource: agentmemory://observation/obs_mtd9q80g_34cb7df50987
tags: ["command argument parsing", "slash commands", "event.get_command_args", "commandrun"]
timestamp: 2026-08-28T18:11:38.125463+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

Searched gateway/slash_commands.py to understand how command arguments are extracted and processed. The codebase consistently uses event.get_command_args() with .strip() across dozens of command handler methods, indicating a standardized pattern for reading slash command arguments. A few handlers further process args with lower(), split(), or delegate to _parse_reasoning_command_args().

## Facts
- Command searched ~/.hermes/hermes-agent/gateway/slash_commands.py for quick_commands, $1, $@, command_args, get_command_args, substitute
- Found 36 matches across lines 296 to 5952
- All matches use event.get_command_args() pattern, mostly chained with .strip()
- Variations include .strip().lower(), (event.get_command_args() or "").strip(), .strip().lower().split()
- Lines 3807-3808 and 4000-4001 pass raw_args to self._parse_reasoning_command_args()
- Line 4760 uses event.get_command_args().split() without strip
- Line 5873 uses .strip().lower().split()

## Concepts
- command argument parsing
- slash commands
- event.get_command_args

## Files
- `~/.hermes/hermes-agent/gateway/slash_commands.py`

_Importance: 5 · Confidence: 1_
