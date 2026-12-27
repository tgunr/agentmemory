---
type: Search
title: Command dispatch structure found in cli.py
description: grep for process_command, cmd_lower, base_cmd, cmd_original patterns
resource: agentmemory://observation/obs_mt34ai9r_5fecd1ba06d9
tags: ["command dispatch", "CLI command handling", "process_command", "search"]
timestamp: 2026-08-21T15:41:45.082045+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A grep search revealed the command dispatch architecture in cli.py. The process_command entry point normalizes input into cmd_lower and cmd_original, then routes to specialized handlers. Multiple command types (skills, battery, model switch, codex runtime) receive cmd_original for parsing, establishing a consistent pattern for CLI command handling.

## Facts
- File: /Users/davec/.hermes/hermes-agent/cli.py
- process_command method defined at line 11771, returns bool
- cmd_lower = command.lower().strip() at line 11782; cmd_original = command.strip() at line 11783
- _base_word = cmd_lower.split()[0].lstrip("/") at line 11788
- Skills commands handled at lines 8050-8065 (search, browse, inspect, install, reload-mcp, reload-skills, browser)
- _handle_battery_command at line 6101 uses cmd_original
- _handle_model_switch at line 11213 uses cmd_original
- _handle_codex_runtime at line 11524 uses cmd_original

## Concepts
- command dispatch
- CLI command handling
- process_command

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
