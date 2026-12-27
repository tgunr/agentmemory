---
type: FileRead
title: Inspect hermes_cli bang shell implementation
description: CLI-only `!` shell mode with approval and cwd resolution
resource: agentmemory://observation/obs_mufms3ob_de161b9ae3fc
tags: ["bang shell", "CLI shell mode", "approval gate", "fileread"]
timestamp: 2026-09-24T14:32:15.510979+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 4
confidence: 1
---
# Summary

The terminal inspection revealed the CLI bang shell module's core behavior, including command parsing, session gating, cwd resolution, and reuse of the terminal approval guards. The output was truncated before showing the remainder of `_bang_env()` and the gateway/caller search results.

## Facts
- `hermes_cli/bang_shell.py` implements `!` shell mode for the interactive CLI without invoking the model.
- `is_bang_command` only matches a leading `!` after surrounding whitespace.
- `parse_bang_command` strips the leading `!`; `!!` yields `!` for shell history expansion.
- `DEFAULT_TIMEOUT = 120`.
- `bang_shell_enabled()` is false for gateway, cron, or platform sessions.
- `resolve_bang_cwd()` uses terminal tool session cwd, then configured cwd.
- `check_bang_approval()` delegates to `_check_all_guards(command, "local", has_host_access=False)`.
- The command output was truncated during `_bang_env()` and later checks.

## Concepts
- bang shell
- CLI shell mode
- approval gate

## Files
- `hermes_cli/bang_shell.py`

_Importance: 4 · Confidence: 1_
