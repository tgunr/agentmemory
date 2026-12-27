---
type: Search
title: Search for "bang_shell" references in tests
description: Located test files exercising bang shell mode behavior
resource: agentmemory://observation/obs_mufd5zgh_1f26007e3080
tags: ["bang shell mode", "CLI command routing", "subprocess execution", "search"]
timestamp: 2026-09-24T10:03:07.067999+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Searched the test suite for bang_shell references to understand coverage of the shell mode feature. The relevant tests live in test_bang_shell_mode.py and a mock in test_subagent_notification_display.py, covering toggle state, subprocess execution, and CLI input routing.

## Facts
- tests/hermes_cli/test_bang_shell_mode.py imports from hermes_cli.bang_shell (bang_shell_enabled, run_bang_command)
- tests/hermes_cli/test_subagent_notification_display.py mocks cli.handle_bang_shell to return False
- test_bang_shell_mode.py covers enabled/disabled toggle, command execution via subprocess.Popen, and handle_bang_shell routing for inputs like "!", "!echo hello-bang", "!exit 3", "!rm -rf ./build", "!ls"
- handle_bang_shell returns True for bang-prefixed commands and False for non-bang input or when disabled

## Concepts
- bang shell mode
- CLI command routing
- subprocess execution

## Files
- `tests/hermes_cli/test_bang_shell_mode.py`
- `tests/hermes_cli/test_subagent_notification_display.py`

_Importance: 3 · Confidence: 1_
