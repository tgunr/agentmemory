---
type: Search
title: Bang command shell functions found across hermes-agent
description: Searched for bang_shell_enabled|is_bang_command|parse_bang_command|run_bang_command in Python files
resource: agentmemory://observation/obs_mumzo6kk_19c971bd5852
tags: ["bang command shell", "shell command execution", "command parsing", "search"]
timestamp: 2026-09-29T18:07:30.880086+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A code search discovered the bang command shell implementation spread across three files in the hermes-agent project. The core logic lives in bang_shell.py, is consumed by cli_info_mixin.py, and is validated by test_bang_shell_mode.py which heavily mocks run_bang_command. This reveals the architecture for executing shell commands prefixed with a bang character.

## Facts
- 33 total matches found across 3 files
- hermes_cli/bang_shell.py defines: is_bang_command (line 23), parse_bang_command (line 32), bang_shell_enabled (line 41), run_bang_command (line 100)
- hermes_cli/cli_info_mixin.py imports and uses these functions around lines 480-502
- tests/hermes_cli/test_bang_shell_mode.py tests these functions and mocks run_bang_command (lines 175-235)

## Concepts
- bang command shell
- shell command execution
- command parsing

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_bang_shell_mode.py`

_Importance: 5 · Confidence: 1_
