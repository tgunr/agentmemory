---
type: FileRead
title: Read command.dispatch implementation
description: Exploring the TUI gateway method dispatch logic
resource: agentmemory://observation/obs_mtf2la7f_f75e0620f135
tags: ["command dispatch pattern", "environment variable sanitization", "subprocess execution", "data redaction", "fileread"]
timestamp: 2026-08-30T00:27:22.727155+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

The agent inspected the `command.dispatch` method in `methods_tools.py` to understand how quick commands are executed. The implementation includes security measures like environment sanitization and output redaction, as well as robustness features for subprocess handling.

## Facts
- The `command.dispatch` method handles "quick commands" (qcmds) defined in configuration.
- Quick commands of type "exec" run via `subprocess.run` with `shell=True`.
- Environment variables are sanitized using `build_subprocess_env` to prevent API key leakage from the TUI server process.
- Subprocess output uses `encoding="utf-8"` and `errors="replace"` to prevent crashes on Windows locale mismatches.
- Output is redacted via `redact_sensitive_text` before being returned.

## Concepts
- command dispatch pattern
- environment variable sanitization
- subprocess execution
- data redaction

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
