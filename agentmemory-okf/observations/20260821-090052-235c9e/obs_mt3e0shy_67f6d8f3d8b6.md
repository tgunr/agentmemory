---
type: FileRead
title: command.dispatch quick command handler in methods_tools.py
description: Lines 445-494 of tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt3e0shy_67f6d8f3d8b6
tags: ["quick commands", "subprocess sanitization", "credential leakage prevention", "TUI gateway", "fileread"]
timestamp: 2026-08-21T20:14:07.938814+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

The command.dispatch handler implements quick command execution in the TUI gateway. For exec-type commands it sanitizes the subprocess environment to avoid leaking API keys, runs the shell command with a 30-second timeout and UTF-8-safe decoding, redacts sensitive output, and returns truncated results or an error. Alias-type commands simply return their target.

## Facts
- Method "command.dispatch" resolves command name via _resolve_name, looks up session by session_id.
- Quick commands loaded from _load_cfg()["quick_commands"]; supports "exec" and "alias" types.
- Exec type runs subprocess with shell=True, 30s timeout, UTF-8 with errors="replace", stdin DEVNULL.
- Environment sanitized via tools.environments.local.build_subprocess_env to prevent credential leakage (API keys in os.environ).
- Output truncated to 4000 chars and passed through agent.redact.redact_sensitive_text.
- Non-zero exit returns error 4018 with output or fallback message; alias type returns target string.

## Concepts
- quick commands
- subprocess sanitization
- credential leakage prevention
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
