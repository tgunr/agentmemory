---
type: FileRead
title: Read process_command method in cli.py
description: Lines 11771-11825 of hermes-agent CLI slash command dispatcher
resource: agentmemory://observation/obs_mt34bgxz_40f2f755593a
tags: ["slash command dispatch", "command alias registry", "pre_command observer hook", "session resume state management", "/exit --delete session cleanup", "fileread"]
timestamp: 2026-08-21T15:42:30.015495+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Read a slice of cli.py showing the process_command method that handles slash command dispatch. It resolves aliases through a central registry, fires a pre-command observer hook, manages /resume pending state, and implements /exit --delete for session cleanup. The file is large and the read was truncated mid-method.

## Facts
- File: /Users/davec/.hermes/hermes-agent/cli.py (21456 lines, 999932 bytes)
- Method process_command dispatches slash commands, lowercasing for dispatch but preserving original case for arguments
- Alias resolution uses central registry hermes_cli.commands.resolve_command
- Fires pre_command observer hook (#64204) before handler runs; observer-only, never raises
- Bare /resume prompt is one-shot; any command except resume/sessions disarms pending resume state
- /quit and /exit support --delete flag to remove session transcripts + SQLite history, ported from gemini-cli#19332
- Read truncated at line 11825; continuation hint: offset=11826

## Concepts
- slash command dispatch
- command alias registry
- pre_command observer hook
- session resume state management
- /exit --delete session cleanup

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
