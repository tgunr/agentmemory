---
type: FileRead
title: Read tui_gateway/methods_tools.py skill command dispatch logic
description: Lines 1210-1245 showing HERMES_HOME rebinding for skill command detection
resource: agentmemory://observation/obs_mt4mx4w9_6abd383f73a9
tags: ["HERMES_HOME override", "skill command detection", "issue #88023", "context isolation", "command dispatch", "fileread"]
timestamp: 2026-08-22T17:11:00.102574+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

The terminal command inspected lines 1210-1245 of tui_gateway/methods_tools.py, revealing dispatch logic that temporarily overrides HERMES_HOME to the session's profile home before checking whether a command is a registered skill command. This addresses issue #88023 where the pool's copied context lacks the profile override, ensuring get_skill_commands() sees the correct profile's skills.external_dirs. Skill commands are rejected here with error 4018, directing users to command.dispatch instead.

## Facts
- File read: ~/.hermes/hermes-agent/tui_gateway/methods_tools.py lines 1210-1245
- Code rebinds HERMES_HOME via set_hermes_home_override/reset_hermes_home_override using session profile_home before calling get_skill_commands()
- References issue #88023: dispatch() runs handler on pool with copied context, so upstream profile override must be re-bound for slash.exec
- Returns error 4018 "skill command: use command.dispatch for {_cmd_key}" if command is found in get_skill_commands()
- Imports get_skill_commands from agent.skill_commands and override helpers from hermes_constants

## Concepts
- HERMES_HOME override
- skill command detection
- issue #88023
- context isolation
- command dispatch

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
