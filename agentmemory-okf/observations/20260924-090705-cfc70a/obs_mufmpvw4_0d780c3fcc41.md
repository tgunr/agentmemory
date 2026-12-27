---
type: FileRead
title: Read bang_shell.py — interactive CLI bang shell mode module
description: ~/.hermes/hermes-agent/hermes_cli/bang_shell.py
resource: agentmemory://observation/obs_mufmpvw4_0d780c3fcc41
tags: ["bang shell mode", "interactive CLI", "approval gate", "session cwd resolution", "fileread"]
timestamp: 2026-09-24T14:30:32.114130+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 4
confidence: 1
---
# Summary

Read the first ~85 lines of bang_shell.py, which defines the CLI-only bang shell mode. It covers detection/parsing of leading-bang commands, session/platform gating, cwd resolution mirroring the terminal tool, and reuse of the terminal tool approval gate. The output was truncated mid-function.

## Facts
- Module implements ``!command`` shell mode for interactive CLI; runs directly in session cwd, never invokes model, zero tokens, no history perturbation
- DEFAULT_TIMEOUT = 120 seconds (kept under terminal tool foreground cap)
- is_bang_command(text): True only when text.strip() starts with "!" — trailing "!" is an ordinary prompt
- parse_bang_command(text): strips leading bang and whitespace; "!!" yields a single literal "!" for shell history expansion
- bang_shell_enabled(): True only for interactive local CLI sessions; false when HERMES_GATEWAY_SESSION, HERMES_CRON_SESSION, or HERMES_SESSION_PLATFORM env vars are set
- resolve_bang_cwd(session_key): mirrors terminal tool cwd order — session recorded cd state first, then TERMINAL_CWD/backend default
- check_bang_approval(command): reuses tools.terminal_tool._check_all_guards (hardline blocklist, deny rules, tirith, dangerous-command prompt); falls back to approved only on import failure
- File content truncated after line ~85 in observation

## Concepts
- bang shell mode
- interactive CLI
- approval gate
- session cwd resolution

## Files
- `~/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 4 · Confidence: 1_
