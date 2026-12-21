---
type: CommandRun
title: Inspect gateway bang-shell dispatch wiring and tests
description: Explored how gateway !command dispatch works, its tests, and CLI bang-shell behavior.
resource: agentmemory://observation/obs_mufmr5t7_acc535a40c57
tags: ["bang shell", "gateway dispatch", "idle commands", "command approval", "zero-token CLI shell mode", "CLI-only design", "commandrun"]
timestamp: 2026-09-24T14:31:31.621762+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 4
confidence: 1
---
# Summary

Inspected the gateway dispatch path for !commands, the dedicated test file, and the CLI bang-shell module. The findings clarify that gateway !commands run through an approval-checked idle-command path while the CLI version is a zero-token shell mode that never invokes the model. This matters for understanding command execution semantics and the boundary between CLI and gateway sessions.

## Facts
- gateway/run_inbound.py lines 442 and 466 comment on bang/slash-stripped free-text spelling; line 1227 dispatches to self._hm_dispatch_bang_shell(event, source).
- _hm_dispatch_bang_shell is defined at line 1244; it imports check_bang_approval, is_bang_command, and run_bang_command from gateway.bang_shell at line 1255, guards with is_bang_command(text) at line 1259, calls check_bang_approval(command) at line 1262, and executes exit_code, output = run_bang_command(command, cwd=cwd or None) at line 1274.
- tests/gateway/test_bang_shell.py verifies !pwd short-circuits idle commands (handled True, reply None, event.text replaced with output /Users/davec), plain 'hello' stays unhandled, disapproved !rm -rf / yields reply 'denied', and '!!' is treated literally and left unhandled.
- hermes_cli/bang_shell.py docstring states !<command> runs in the session working directory, the model is never invoked so it costs zero tokens and cannot perturb role alternation or the prompt cache; it is CLI-only by design because gateway/API/cron sessions have their own shells and no composer (bang_shell_enabled).
- Output was truncated after the imports in hermes_cli/bang_shell.py: os, subprocess, contextlib.suppress, and typing.Optional.

## Concepts
- bang shell
- gateway dispatch
- idle commands
- command approval
- zero-token CLI shell mode
- CLI-only design

## Files
- `gateway/run_inbound.py`
- `tests/gateway/test_bang_shell.py`
- `hermes_cli/bang_shell.py`

_Importance: 4 · Confidence: 1_
