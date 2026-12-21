---
type: CommandRun
title: Inspect terminal_tool_guards.py functions
description: Listed guard module and grepped for USR1 and function definitions
resource: agentmemory://observation/obs_mx8zcc8q_0a2a19fa31a2
tags: ["terminal tool guards", "command safety validation", "gateway lifecycle blocking", "long-lived server detection", "background command detection", "commandrun"]
timestamp: 2026-12-04T12:48:38.906613+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 3
confidence: 1
---
# Summary

Command inspected the Hermes agent terminal tool guard module to locate lifecycle and command-blocking logic. The grep confirmed a set of helpers for detecting long-lived servers, backgrounded commands, and gateway/self-repo/locked-skill blocks. No USR1 handler or "restart, stop, or uninstall" string was present in the matched definitions.

## Facts
- terminal_tool_guards.py exists at /Users/davec/.hermes/hermes-agent/tools/terminal_tool_guards.py (33741 bytes, Nov 25 11:31)
- Command combined ls, echo separator, and grep -n of guards file with head -60; exit code 0
- Grep matched only "def " lines, not USR1 or the "restart, stop, or uninstall" phrase
- Key functions found: _validate_workdir, _safe_command_preview, _blocked_json, _strip_quotes, _blank_fd_redirect, _has_flag, _git_runs_command, _command_word
- Server/lifecycle helpers: _vite_one_shot, _is_bounded_server_form, _is_detached_compose_up, _is_data_command, _follows_logs, _returns_promptly, _starts_long_lived_server, _looks_like_help_or_version_command, _foreground_background_guidance, _strip_trailing_amp, _approval_identity, trailing_amp_background_command
- Guard entry points: gateway_lifecycle_block (line 561), self_repo_block (line 655), locked_skill_block (line 683)
- A class-like structure around lines 329-389 includes properties parsed, is_data, piped_to_runner, writes_a_file, harmless_after, excused

## Concepts
- terminal tool guards
- command safety validation
- gateway lifecycle blocking
- long-lived server detection
- background command detection

## Files
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool_guards.py`

_Importance: 3 · Confidence: 1_
