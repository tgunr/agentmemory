---
type: FileRead
title: Bang shell mode implementation in bang_shell.py
description: Read source for interactive !command shell execution in the Hermes CLI.
resource: agentmemory://observation/obs_mun2eikm_6ccef8ff70c2
tags: ["bang shell mode", "interactive CLI", "terminal tool approval guards", "session working directory resolution", "zero-token shell commands", "fileread"]
timestamp: 2026-09-29T19:23:58.723502+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Read bang_shell.py to confirm how interactive CLI submissions beginning with an exclamation mark run shell commands without model turns. The module enforces CLI-only activation, parses bang input safely, resolves the session working directory like the terminal tool, and reuses terminal approval guards. This keeps bang commands cheap and safe while limiting execution to local interactive sessions.

## Facts
- bang_shell.py implements interactive CLI shell mode for submissions starting with an exclamation mark; commands run directly in the session working directory without invoking the model, adding no user/assistant/tool-result messages, costing zero tokens, and avoiding role-alternation or prompt-cache perturbation.
- It is CLI-only by design: gateway, API, and cron sessions have their own shells and no composer; bang_shell_enabled returns false when HERMES_GATEWAY_SESSION or HERMES_CRON_SESSION is enabled or HERMES_SESSION_PLATFORM is set, avoiding remote execution without an approving human.
- is_bang_command requires a string whose stripped form starts with an exclamation mark; parse_bang_command strips the leading mark and surrounding whitespace, returns an empty string for a bare submission, and maps a double bang to a single bang because the second bang belongs to shell history expansion.
- DEFAULT_TIMEOUT is 120 seconds, intentionally below the terminal tool foreground cap so an accidental !sleep 999 cannot wedge the composer; the user can still interrupt with Ctrl+C.
- resolve_bang_cwd mirrors the terminal tool order, using get_session_cwd(session_key) first, then the configured TERMINAL_CWD or backend cwd, and returns None when unavailable or on errors.
- check_bang_approval reuses tools.terminal_tool._check_all_guards so the hardline blocklist, user deny rules, tirith findings, and dangerous-command prompt apply to user-typed bang commands; it falls back to approved True only when the gate cannot be imported, not as a policy decision.

## Concepts
- bang shell mode
- interactive CLI
- terminal tool approval guards
- session working directory resolution
- zero-token shell commands

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 3 · Confidence: 1_
