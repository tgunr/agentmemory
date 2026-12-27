---
type: FileRead
title: Read hermes_cli/bang_shell.py
description: Implements `!command` interactive CLI shell mode
resource: agentmemory://observation/obs_mun3tu2u_461e0d3b7d4d
tags: ["bang shell", "CLI shell mode", "approval gate", "session cwd", "fileread"]
timestamp: 2026-09-29T20:03:53.093192+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The file defines zero-token interactive `!` shell commands for the local CLI. It includes command parsing, session gating, working-directory resolution, and reuse of terminal-tool approval guards. The read ended before the complete _bang_env implementation.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py
- DEFAULT_TIMEOUT is 120 seconds
- is_bang_command detects text whose stripped value starts with `!`
- parse_bang_command removes the leading `!`; `!!` becomes `!`
- bang_shell_enabled is false for gateway, cron, or platform sessions
- resolve_bang_cwd prefers session cwd, then TERMINAL_CWD/backend default
- check_bang_approval reuses tools.terminal_tool._check_all_guards with local backend and no host access
- Output was truncated while showing _bang_env

## Concepts
- bang shell
- CLI shell mode
- approval gate
- session cwd

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 4 · Confidence: 1_
