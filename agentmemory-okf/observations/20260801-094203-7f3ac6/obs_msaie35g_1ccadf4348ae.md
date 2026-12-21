---
type: FileRead
title: Bang shell CLI module read
description: Interactive CLI leading-! shell command support in hermes_cli
resource: agentmemory://observation/obs_msaie35g_1ccadf4348ae
tags: ["bang shell mode", "interactive CLI", "shell command execution", "command approval guards", "terminal tool integration", "session working directory", "gateway and cron session gating", "zero-token command execution", "fileread"]
timestamp: 2026-08-01T15:11:07.619135+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 3
confidence: 1
---
# Summary

The read inspected bang_shell.py, which implements a leading-! shell mode for the interactive CLI so users can run commands directly without invoking the model. The module routes commands through the same approval guards as the terminal tool and disables the feature for gateway, API, and cron sessions while resolving the working directory from the session's recorded cd state.

## Facts
- The file /Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py implements shell mode for the interactive CLI when a submission starts with a leading ! after surrounding whitespace.
- Bang commands run directly in the session working directory without invoking the model, and no user message, assistant message, or tool result enters conversation history, so the command costs zero tokens and does not perturb role alternation or prompt caching.
- Bang commands pass through the same dangerous-pattern approval gate as the terminal tool via tools.approval.check_all_command_guards, reached through tools.terminal_tool._check_all_guards, so CLI approval callbacks and Docker host-access handling behave identically.
- The feature is CLI-only: gateway, API, and cron sessions have their own shells and no composer, so bang_shell_enabled disables the feature there.
- bang_shell_enabled returns False when HERMES_GATEWAY_SESSION or HERMES_CRON_SESSION is enabled or when HERMES_SESSION_PLATFORM is nonempty, and True only for interactive local CLI sessions.
- is_bang_command recognizes only a leading ! after stripping; text that merely contains ! mid-text such as fix the bug! remains an ordinary prompt.
- parse_bang_command returns the command inside a bang submission: !ls maps to ls, !  ls -la maps to ls -la, !! maps to a literal !, and ! maps to an empty string.
- DEFAULT_TIMEOUT is 120 seconds, chosen as an interactive convenience ceiling below the terminal tool foreground cap so Ctrl+C can stop output and an accidental !sleep 999 should not wedge the composer.
- resolve_bang_cwd tries terminal_tool.get_session_cwd for the session's recorded cd state first, then the configured TERMINAL_CWD or backend default; None means let the subprocess inherit the process cwd.
- The tool output was truncated after the start of resolve_bang_cwd.

## Concepts
- bang shell mode
- interactive CLI
- shell command execution
- command approval guards
- terminal tool integration
- session working directory
- gateway and cron session gating
- zero-token command execution
- Python

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 3 · Confidence: 1_
