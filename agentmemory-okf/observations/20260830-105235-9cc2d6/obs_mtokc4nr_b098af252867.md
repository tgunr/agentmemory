---
type: CommandRun
title: Viewed command dispatch logic in tui_gateway methods
description: sed lines 461-520 of methods_tools.py
resource: agentmemory://observation/obs_mtokc4nr_b098af252867
tags: ["command dispatch", "quick commands", "shell argument expansion", "plugin command handler", "profile skill command", "commandrun"]
timestamp: 2026-09-05T15:54:04.296033+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

Read lines 461-520 of methods_tools.py, revealing the command.dispatch stage functions for the TUI gateway. The code handles quick command argument substitution, execution of configured exec/alias commands, plugin command resolution, and profile skill command detection. This is routine code inspection of the command routing layer.

## Facts
- File path: ~/.hermes/hermes-agent/tui_gateway/methods_tools.py
- _substitute_quick_command_args expands $1 (full prompt) and $@ (whitespace-separated words) with shell escaping via shlex.quote
- _dispatch_quick loads quick_commands from config, supports exec and alias types, runs exec via subprocess.run with shell=True, 30s timeout, 4000-char output cap, and redaction
- _plugin_command_handler retrieves handlers from hermes_cli.plugins; _run_plugin_command resolves and stringifies plugin command results
- _is_profile_skill_command checks whether /base is a skill command of the session's profile, requiring HERMES_HOME to be bound upstream

## Concepts
- command dispatch
- quick commands
- shell argument expansion
- plugin command handler
- profile skill command

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 2 · Confidence: 1_
