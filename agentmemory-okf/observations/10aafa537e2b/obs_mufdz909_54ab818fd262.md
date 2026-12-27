---
type: CommandRun
title: Bang command shell feature detected in gateway agent
description: ~/.hermes/hermes-agent — git status and grep of run_inbound.py
resource: agentmemory://observation/obs_mufdz909_54ab818fd262
tags: ["bang commands", "shell command execution", "gateway agent", "command approval", "commandrun"]
timestamp: 2026-09-24T10:25:52.470896+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

A terminal command inspected the hermes-agent repository, revealing an in-progress "bang command" shell execution feature. gateway/run_inbound.py is modified to detect bang commands, request approval, and run shell commands via functions imported from the new gateway/bang_shell.py module, which also has a corresponding test file.

## Facts
- Working directory: ~/.hermes/hermes-agent
- Modified file: gateway/run_inbound.py
- New untracked file: gateway/bang_shell.py
- New untracked file: tests/gateway/test_bang_shell.py
- run_inbound.py line 1251 sets event.text = USAGE_HINT
- run_inbound.py line 1255 imports check_bang_approval, is_bang_command, run_bang_command from gateway.bang_shell
- run_inbound.py lines 1259, 1262, 1274 call is_bang_command, check_bang_approval, run_bang_command respectively

## Concepts
- bang commands
- shell command execution
- gateway agent
- command approval

## Files
- `gateway/run_inbound.py`
- `gateway/bang_shell.py`
- `tests/gateway/test_bang_shell.py`

_Importance: 6 · Confidence: 1_
