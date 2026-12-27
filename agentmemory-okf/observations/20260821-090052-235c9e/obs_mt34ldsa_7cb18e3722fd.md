---
type: file_edit
title: Add _substitute_quick_command_args helper to methods_tools.py
description: Patch applied to tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt34ldsa_7cb18e3722fd
tags: ["Python", "shell argument substitution", "shlex.quote", "quick commands", "file_edit"]
timestamp: 2026-08-21T15:50:12.487160+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A patch inserted a new helper function _substitute_quick_command_args into methods_tools.py. The function substitutes $1/$@ placeholders in command strings with shell-quoted user arguments via shlex.quote, preventing empty expansion. It is intended for use by command.dispatch and _handle_message quick_commands exec paths.

## Facts
- Inserted function _substitute_quick_command_args(cmd: str, arg: str) -> str into methods_tools.py
- Function replaces $1/$@ placeholders with shell-quoted arg using shlex.quote
- Returns cmd unchanged if arg is empty/falsy
- Intended for command.dispatch and _handle_message quick_commands exec paths
- Patch applied successfully; lint status ok
- Warning: file was previously read with partial pagination

## Concepts
- Python
- shell argument substitution
- shlex.quote
- quick commands

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
