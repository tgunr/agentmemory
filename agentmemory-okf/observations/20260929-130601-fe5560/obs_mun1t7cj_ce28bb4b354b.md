---
type: FileRead
title: Read bang_shell.py CLI shell mode module
description: Interactive ``!`` commands with zero token cost
resource: agentmemory://observation/obs_mun1t7cj_ce28bb4b354b
tags: ["bang shell", "CLI command execution", "approval gate", "fileread"]
timestamp: 2026-09-29T19:07:24.332975+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read the module implementing CLI-only bang shell commands. It runs shell commands directly in the session working directory without invoking the model, applies the terminal approval guards, and restricts usage to interactive local sessions.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py
- DEFAULT_TIMEOUT = 120 seconds, kept below the terminal tool foreground cap
- is_bang_command(text) is true only when stripped text starts with "!"
- parse_bang_command strips the leading "!" and surrounding whitespace; bare "!" returns ""
- bang_shell_enabled() is false for gateway, cron, or platform sessions via environment variables
- resolve_bang_cwd uses terminal tool session cwd, then configured cwd
- check_bang_approval delegates to tools.terminal_tool._check_all_guards
- Observed file content was truncated during check_bang_approval

## Concepts
- bang shell
- CLI command execution
- approval gate

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
