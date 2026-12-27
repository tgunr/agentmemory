---
type: file_write
title: Authored autocomplete-visibility reference doc for slash commands
description: Documents why quick_commands run but don't appear in the / popover
resource: agentmemory://observation/obs_mtf8hvz4_3a85c6cdf5a9
tags: ["slash command autocomplete", "quick_commands vs skill commands", "get_skill_commands global scan", "stale backend orphan process", "file_write"]
timestamp: 2026-08-30T03:12:42.012566+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 7
confidence: 1
---
# Summary

Created a reference document explaining the three exposure surfaces for slash commands and why quick_command-only entries run and list but stay invisible in the / autocomplete popover. It also documents the global skill scan, stale backend/orphan process trap, two candidate fixes, and a verified diagnostic snippet.

## Facts
- Wrote /Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/autocomplete-visibility.md (3251 bytes)
- complete.slash popover reads skill commands via get_skill_commands(), not quick_commands
- commands.catalog and command.dispatch both read quick_commands ("User commands")
- get_skill_commands() scans ~/.hermes/skills/ globally, ignoring active profile
- SSH backend scans skills once at startup; orphan backends (PPID 1) cause stale scans
- Fixes: add SKILL.md shim, or merge quick_commands into tui_gateway/methods_complete.py
- Do not set HERMES_HOME when probing get_skill_commands(); it hides all commands

## Concepts
- slash command autocomplete
- quick_commands vs skill commands
- get_skill_commands global scan
- stale backend orphan process

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/autocomplete-visibility.md`

_Importance: 7 · Confidence: 1_
