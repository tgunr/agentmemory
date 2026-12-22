---
type: Search
title: Bang shell command handler references across codebase
description: grep for run_bang_command, handle_bang_shell, is_bang_command, parse_bang_command in hermes-agent
resource: agentmemory://observation/obs_mun0l2z8_a8ef843bc5ae
tags: ["bang shell command handling", "CLI mixin pattern", "shell command execution", "manejo de comandos shell bang", "search"]
timestamp: 2026-09-29T18:33:05.870697+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A code search mapped the bang shell feature: parsing commands prefixed with !, executing them via subprocess with optional cwd/timeout/writer, and gating through handle_bang_shell in two runtime mixins. Tests mock the handler to disable shell execution and directly test parsing and execution behavior.

## Facts
- bang_shell.py defines is_bang_command (line 23), parse_bang_command (line 32), and run_bang_command (line 100)
- cli_info_mixin.py line 469 defines handle_bang_shell which orchestrates is_bang_command, parse_bang_command, resolve_bang_cwd, run_bang_command
- handle_bang_shell is invoked from cli_modal_mixin.py line 143 and cli_tui_runtime_mixin.py line 102
- tests mock cli.handle_bang_shell = lambda text: False in completion_backlog_probe.py line 56 and test_subagent_notification_display.py line 33
- test_bang_shell_mode.py covers is_bang_command, parse_bang_command, run_bang_command with cwd, timeout, stderr, and exit code scenarios

## Concepts
- bang shell command handling
- CLI mixin pattern
- shell command execution
- manejo de comandos shell bang

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_modal_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_runtime_mixin.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_bang_shell_mode.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_subagent_notification_display.py`

_Importance: 5 · Confidence: 1_
