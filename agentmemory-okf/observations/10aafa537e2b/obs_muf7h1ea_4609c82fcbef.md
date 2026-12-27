---
type: Search
title: Located command dispatch and busy handler definitions
description: Searched Hermes CLI codebase for process_command and _handle_busy_command
resource: agentmemory://observation/obs_muf7h1ea_4609c82fcbef
tags: ["command dispatch", "busy command handler", "CLI command processing", "search"]
timestamp: 2026-09-24T07:23:45.100174+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the Hermes agent codebase to locate command dispatch logic. It found process_command in cli.py and the synchronous _handle_busy_command in cli_commands_mixin.py, plus a worktree duplicate and a separate async Slack gateway implementation with a different signature.

## Facts
- cli.py:1149 defines process_command(self, command: str) -> bool
- hermes_cli/cli_commands_mixin.py:2620 defines _handle_busy_command(self, cmd: str)
- Duplicate busy handler in .kilo/worktrees/foil-mailman/hermes_cli/cli_commands_mixin.py:3603
- Slack gateway variant at gateway/slash_commands.py:979 is async and takes MessageEvent

## Concepts
- command dispatch
- busy command handler
- CLI command processing

## Files
- `cli.py`
- `hermes_cli/cli_commands_mixin.py`
- `.kilo/worktrees/foil-mailman/hermes_cli/cli_commands_mixin.py`
- `gateway/slash_commands.py`

_Importance: 5 · Confidence: 1_
