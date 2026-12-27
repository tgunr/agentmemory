---
type: FileRead
title: Read command.resolve and command.dispatch handlers in methods_tools.py
description: TUI gateway RPC methods for resolving and dispatching slash commands
resource: agentmemory://observation/obs_mt4c0ydr_1eb0faa8d68d
tags: ["quick commands", "subprocess env sanitization", "command dispatch", "TUI gateway", "fileread"]
timestamp: 2026-08-22T12:06:02.507137+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

Inspected lines 425-475 of tui_gateway/methods_tools.py revealing the command.resolve and command.dispatch RPC handlers. The dispatch path supports quick commands of type exec, running them in a sanitized subprocess environment to avoid leaking API keys from the gateway process.

## Facts
- command.resolve calls hermes_cli.commands.resolve_command and returns canonical, description, category; errors 4011 (unknown) or 5012 (exception)
- command.dispatch resolves name via _resolve_name, fetches session from _sessions, loads quick_commands from _load_cfg()
- For exec-type quick commands, env is sanitized via tools.environments.local.build_subprocess_env to prevent credential leakage
- Subprocess runs with shell=True, capture_output, text, encoding utf-8 errors=replace, timeout=30, stdin=DEVNULL
- Command string is built via _substitute_quick_command_args(qc command, arg); uses hermes_cli._subprocess_compat.windows_hide_flags

## Concepts
- quick commands
- subprocess env sanitization
- command dispatch
- TUI gateway

## Files
- `tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
