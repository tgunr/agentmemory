---
type: FileRead
title: Bang shell mode for interactive CLI
description: Read implementation of !command handling in hermes_cli/bang_shell.py
resource: agentmemory://observation/obs_muflxsr9_cd07b52ee461
tags: ["bang shell mode", "terminal approval guards", "working directory resolution", "CLI session gating", "fileread"]
timestamp: 2026-09-24T14:08:41.683231+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

The file read defines CLI !command shell mode for the Hermes interactive CLI, executing shell commands without a model turn. It enforces interactive-only availability, resolves the same working directory as the terminal tool, and reuses terminal approval guards so bang commands are not an unguarded remote execution path. This matters because it provides zero-token local shell access while preserving policy and session-safety boundaries.

## Facts
- The module implements CLI-only !command shell mode that runs directly in the session working directory without invoking the model, so no user/assistant message or tool result enters history and the command costs zero tokens without perturbing role alternation or the prompt cache.
- Detection uses is_bang_command only when text.strip().startswith("!"), so a leading bang after surrounding whitespace triggers shell mode and trailing punctuation like "fix the bug!" remains a normal prompt; parse_bang_command strips the first character and surrounding whitespace, returns empty for bare input, and maps "!!" to a literal "!" for shell history expansion.
- DEFAULT_TIMEOUT is 120 seconds, kept below the terminal tool foreground cap so an accidental long bang command cannot wedge the composer; the user can still Ctrl+C.
- bang_shell_enabled returns true only for interactive local CLI sessions and disables bang shell when HERMES_GATEWAY_SESSION or HERMES_CRON_SESSION is enabled or when HERMES_SESSION_PLATFORM is set, avoiding remote execution without an approving human.
- resolve_bang_cwd uses get_session_cwd(session_key) first, then _get_env_config() cwd or the terminal backend default, and returns None if imports or lookups fail.
- check_bang_approval routes commands through tools.terminal_tool._check_all_guards, applying the hardline blocklist, user deny rules, tirith findings, and dangerous-command prompt; it falls back to approved True only when the gate cannot be imported, treating that as a broken install rather than a policy decision.

## Concepts
- bang shell mode
- terminal approval guards
- working directory resolution
- CLI session gating

## Files
- `hermes_cli/bang_shell.py`

_Importance: 3 · Confidence: 1_
