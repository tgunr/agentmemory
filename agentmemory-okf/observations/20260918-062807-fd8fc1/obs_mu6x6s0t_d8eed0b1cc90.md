---
type: file_edit
title: Add argument substitution for exec-type quick commands
description: tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mu6x6s0t_d8eed0b1cc90
tags: ["quick command argument substitution", "subprocess command sanitization", "shell variable expansion ($1, $@)", "file_edit"]
timestamp: 2026-09-18T12:13:40.825869+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

A patch edited methods_tools.py to add argument substitution for exec-type quick commands. Before executing a command via subprocess.run, the command string is now run through substitute_quick_command_args to replace $1/$@ with the user's typed arguments, preventing empty expansion in the shell. Lint passed with no errors.

## Facts
- Modified file: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Changed subprocess.run call for qc type "exec" to first pass command through _tools_mod("hermes_cli.quick_command_args").substitute_quick_command_args(command, arg)
- Purpose: substitute $1 / $@ placeholders with user's typed args so prompts reach the script instead of expanding to empty in the subprocess shell
- Lint status: ok, patch applied successfully
- Warning: file was previously read with pagination (partial view); use patch or read remaining pages before overwriting

## Concepts
- quick command argument substitution
- subprocess command sanitization
- shell variable expansion ($1, $@)

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
