---
type: FileRead
title: Read catalog-building logic in methods_tools.py
description: Lines 380-414 of 2643 in tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mtf7v2qj_0119de34ff58
tags: ["command catalog building", "plugin command discovery", "skill command scanning", "argument mode detection", "fileread"]
timestamp: 2026-08-30T02:54:57.687034+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 4
confidence: 1
---
# Summary

Read a section of methods_tools.py that builds the TUI command catalog. It collects plugin commands into category maps, determines argument modes, then scans skill commands via scan_skill_commands() and attaches usage/origin metadata from _skill_usage_lookup() for ranking. Descriptions are truncated to 120 chars. This is core catalog assembly logic that surfaces commands and skills to the TUI.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Read lines 380-414 of 2643 total lines; output was truncated
- Plugin command discovery builds commands dict with argument_mode and desktop fields; argument_mode defaults to "text" if hint exists, else None
- Skill commands are scanned via agent.skill_commands.scan_skill_commands()
- _skill_usage_lookup() provides usage and origin per skill command for catalog ranking
- Skill descriptions are truncated to 120 characters with ellipsis when appended to all_pairs
- Discovery failures set warning messages (plugin or skill discovery unavailable)

## Concepts
- command catalog building
- plugin command discovery
- skill command scanning
- argument mode detection

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
