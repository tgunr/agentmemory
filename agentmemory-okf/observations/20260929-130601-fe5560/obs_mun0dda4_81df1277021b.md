---
type: FileRead
title: Read bang_shell.py shell command execution logic
description: Lines 89-141 of hermes_cli/bang_shell.py
resource: agentmemory://observation/obs_mun0dda4_81df1277021b
tags: ["bang command execution", "subprocess environment sanitization", "secrets filtering", "fileread"]
timestamp: 2026-09-29T18:27:05.975760+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read the tail of bang_shell.py showing _bang_env() and run_bang_command(). These functions execute user-typed shell commands with a sanitized environment that excludes Hermes secrets, stream output live to the terminal, and handle timeouts and interrupts safely. This is security-relevant because it draws a boundary between the CLI process environment and user-supplied commands.

## Facts
- _bang_env() builds a subprocess env via tools.environments.local.build_subprocess_env(), filtering Hermes-managed provider API keys
- run_bang_command() executes a command with shell=True, streaming merged stdout/stderr through a writer callback (default print)
- Returns exit code 127 on launch failure, 124 on timeout, 130 on KeyboardInterrupt; output goes only to the user terminal, not history
- shell=True is intentional because the human typed the command, not the model; Windows creationflags handled via hermes_cli._subprocess_compat.windows_hide_flags()
- File is 141 lines total, 6026 bytes; read was not truncated

## Concepts
- bang command execution
- subprocess environment sanitization
- secrets filtering

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
