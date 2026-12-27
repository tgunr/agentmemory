---
type: CommandRun
title: Searched codebase for bang shell command implementation
description: grep for bang_shell_enabled, is_bang_command, handle_bang_shell references
resource: agentmemory://observation/obs_mufcalgo_65d6613b78df
tags: ["bang shell command", "CLI shell escape handling", "commandrun"]
timestamp: 2026-09-24T09:38:42.598510+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A terminal grep located the bang shell feature across the Hermes CLI codebase. The feature lets users run shell commands prefixed with !, gated by handle_bang_shell which checks is_bang_command and bang_shell_enabled. It is wired into modal and TUI runtime mixins, with an eval mock disabling it and a dedicated test suite in a foil-mailman worktree covering approval and denial cases.

## Facts
- Command searched ~/.hermes/hermes-agent for bang shell related Python references, excluding tests
- handle_bang_shell defined in hermes_cli/cli_info_mixin.py:467, gates on is_bang_command and bang_shell_enabled
- is_bang_command and bang_shell_enabled defined in hermes_cli/bang_shell.py:23 and :41
- handle_bang_shell is invoked from cli_modal_mixin.py:143 and cli_tui_runtime_mixin.py:102
- Eval file ./evals/completion_backlog_probe.py mocks cli.handle_bang_shell to return False
- Comprehensive tests exist in .kilo/worktrees/foil-mailman/tests/cli/test_bang_shell_mode.py covering is_bang_command, bang_shell_enabled, and handle_bang_shell behavior

## Concepts
- bang shell command
- CLI shell escape handling

## Files
- `~/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `~/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `~/.hermes/hermes-agent/hermes_cli/cli_modal_mixin.py`
- `~/.hermes/hermes-agent/hermes_cli/cli_tui_runtime_mixin.py`
- `~/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tests/cli/test_bang_shell_mode.py`

_Importance: 5 · Confidence: 1_
