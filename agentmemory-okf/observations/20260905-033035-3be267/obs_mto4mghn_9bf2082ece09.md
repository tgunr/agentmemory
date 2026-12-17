---
type: FileRead
title: Inspect cli.py slash command handling
description: Examining implementation of slash commands and quick commands
resource: agentmemory://observation/obs_mto4mghn_9bf2082ece09
tags: ["slash command dispatch", "quick commands", "command precedence", "subprocess execution", "fileread"]
timestamp: 2026-09-05T08:34:12.342476+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 5
confidence: 1
---
# Summary

The user inspected a specific range of `cli.py` from the git history to understand how slash commands are dispatched and how quick commands are implemented. This reveals the precedence logic and the mechanism for executing user-defined shell commands.

## Facts
- Slash commands follow a precedence order: quick_commands -> plugins -> bundles -> skills -> prefix expansion.
- Quick commands support two types: 'alias' (re-dispatches command) and 'exec' (runs shell snippet via subprocess).
- A bare `/resume` command sets `_pending_resume_sessions` to allow single-digit session selection.
- The `exec` quick command type uses `shell=True` and a sanitized environment via `build_subprocess_env()`.

## Concepts
- slash command dispatch
- quick commands
- command precedence
- subprocess execution

## Files
- `cli.py`

_Importance: 5 · Confidence: 1_
