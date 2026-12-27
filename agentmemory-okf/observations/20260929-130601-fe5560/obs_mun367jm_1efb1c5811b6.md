---
type: FileRead
title: handle_bang_shell method in cli_info_mixin.py
description: Bang shell (!command) execution flow in CLI info mixin
resource: agentmemory://observation/obs_mun367jm_1efb1c5811b6
tags: ["bang shell mode", "CLI command execution", "approval gating", "fileread"]
timestamp: 2026-09-29T19:45:30.801327+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Inspected the handle_bang_shell implementation, which handles !command submissions by validating bang mode, parsing, approval-checking, and executing the command without affecting conversation history or tokens. Bang mode is intentionally disabled for gateway/cron/API contexts.

## Facts
- Method `handle_bang_shell(self, text)` at line 469 in /Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py
- Returns True when handled, False when text is not a bang command or bang mode disabled for context (gateway/cron/API)
- Dispatched from input loop BEFORE slash routing and before queuing for agent; never touches conversation_history, zero tokens
- Imports from cli and hermes_cli.bang_shell: USAGE_HINT, bang_shell_enabled, check_bang_approval, is_bang_command, parse_bang_command, resolve_bang_cwd, run_bang_command
- Bare `!` prints USAGE_HINT and returns True
- Approval check via check_bang_approval; on denial prints escaped message and returns True
- Runs command with cwd from resolve_bang_cwd(session_id), output via _console_print of _rich_text_from_ansi lines
- Non-zero exit code prints "! exited {exit_code}"

## Concepts
- bang shell mode
- CLI command execution
- approval gating

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`

_Importance: 5 · Confidence: 1_
