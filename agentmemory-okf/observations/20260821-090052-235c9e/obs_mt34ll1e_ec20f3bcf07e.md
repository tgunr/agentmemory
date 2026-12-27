---
type: FileRead
title: command.dispatch quick command execution logic
description: Reading lines 440-494 of methods_tools.py (file: 2587 lines, 100998 bytes)
resource: agentmemory://observation/obs_mt34ll1e_ec20f3bcf07e
tags: ["quick command execution", "subprocess environment sanitization", "credential leakage prevention", "TUI gateway command dispatch", "fileread"]
timestamp: 2026-08-21T15:50:21.885122+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Read the command.dispatch handler implementing quick command execution and alias resolution. The exec path sanitizes the environment to prevent API key leakage, runs shell commands with a 30-second timeout, truncates output to 4000 characters, and redacts sensitive text before returning results or error 4018 on failure. This is security-critical code because the TUI server process holds all API keys in its environment.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Method "command.dispatch" handles quick commands of type "exec" and "alias" from config
- Exec commands run via subprocess.run with shell=True, sanitized env, 30s timeout, stdin=DEVNULL, windows_hide_flags()
- Output decoded with encoding="utf-8", errors="replace" for Windows locale compatibility (#53137)
- Output truncated to 4000 chars and passed through agent.redact.redact_sensitive_text
- Non-zero exit returns error code 4018; alias commands return the target reference
- Security comment warns quick commands run in the TUI server process which has all API keys in os.environ

## Concepts
- quick command execution
- subprocess environment sanitization
- credential leakage prevention
- TUI gateway command dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
