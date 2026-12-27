---
type: FileRead
title: CLI command dispatch: quick commands (exec/alias)
description: cli.py around line 12320, command handler routing
resource: agentmemory://observation/obs_mt4c6v0o_3e7e87aff395
tags: ["CLI command dispatch", "quick commands", "subprocess execution", "credential sanitization", "fileread"]
timestamp: 2026-08-22T12:10:38.085107+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

Read a slice of cli.py showing the CLI's command dispatch. After handling wake/busy/indicator, it falls through to user-defined quick commands from config, supporting exec (subprocess with sanitized env and 30s timeout) and alias types. Exec commands substitute $1/$@ with quoted user args and redact sensitive output.

## Facts
- File: /Users/davec/.hermes/hermes-agent/cli.py, lines ~12320-12390
- Dispatches canonical commands "wake", "busy", "indicator" to dedicated handlers
- Else branch resolves user-defined quick_commands from config (bypasses agent loop, no LLM call)
- base_cmd = cmd_lower.split()[0]; checks base_cmd.lstrip("/") in quick_commands
- type "exec": runs shell command via subprocess.run(shell=True, timeout=30, sanitized env via build_subprocess_env, windows_hide_flags)
- Exec substitutes $1 and $@ placeholders with shlex.quote(user_args) derived from cmd_original
- Exec output redacted via redact_sensitive_text and rendered through _rich_text_from_ansi
- type "alias": reads target = qcmd.get("target", "").strip()

## Concepts
- CLI command dispatch
- quick commands
- subprocess execution
- credential sanitization

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
