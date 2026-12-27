---
type: Search
title: Search for "slash" quick_command type value across codebase
description: Investigating whether "slash" is a valid quick_command type
resource: agentmemory://observation/obs_mt4iirjg_23d3f181f8c6
tags: ["slash commands", "quick_command", "plugin command registration", "search"]
timestamp: 2026-08-22T15:07:51.144878+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

The search confirmed slash commands are extensively used in hermes_cli (plugins, skills, bundles, approval) but "slash" is not used as a quick_command type value anywhere in the main codebase. This suggests quick_commands use a different type system than slash commands, or "slash" type may not yet be implemented.

## Facts
- Found 18+ references to slash commands in hermes_cli/ including plugins.py registration, skills_hub.py, bundles.py, and approval_mode.py
- No matches for "slash" as a quick_command type value in main codebase (only Python stdlib/idlelib matches)
- plugins.py has slash command registration at line 2103+ with plugin slash commands and handler lookup at line 6458
- Search excluded test files, node_modules, and .venv directories

## Concepts
- slash commands
- quick_command
- plugin command registration

## Files
- `hermes_cli/plugins.py`
- `hermes_cli/skills_hub.py`
- `hermes_cli/bundles.py`

_Importance: 4 · Confidence: 1_
