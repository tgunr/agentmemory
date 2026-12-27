---
type: file_edit
title: Added !bang shell command execution to prompt.submit
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_muokikmf_860531173a66
tags: ["shell command execution", "RPC method handler", "message streaming frames", "bang mode", "file_edit"]
timestamp: 2026-09-30T20:38:47.269192+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A patch added shell "bang mode" (!<command>) to the prompt.submit RPC handler in methods_prompt.py. The feature executes user shell commands in the session cwd and streams stdout/stderr as synthetic message frames without touching the model context or durable transcript. LSP diagnostics flag Python 3.10+ union syntax and an undefined _emit variable, indicating the edit needs surrounding context or imports to be valid.

## Facts
- Patched methods_prompt.py to insert bang-shell handling before @method("prompt.submit")
- Added _bang_command(text) -> str | None to extract shell command after leading !
- Added _run_bang_turn(rid, sid, session, text) that runs command synchronously via hermes_cli.bang_shell.run_bang_command
- Bang output streams through message.start → message.delta → message.complete frames; model is not invoked and transcript/DB rows are untouched
- Added _BANG_EXEC_TIMEOUT = 120 matching hermes_cli.bang_shell.DEFAULT_TIMEOUT
- LSP diagnostics report union syntax requires Python 3.10+ and _emit is undefined at multiple lines

## Concepts
- shell command execution
- RPC method handler
- message streaming frames
- bang mode

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
