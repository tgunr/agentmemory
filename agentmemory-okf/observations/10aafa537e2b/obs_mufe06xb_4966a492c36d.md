---
type: Search
title: Bang command shell execution references found across gateway and CLI
description: Searched for _hm_dispatch_idle_commands, run_bang_command, is_bang_command, check_bang_approval in Python files
resource: agentmemory://observation/obs_mufe06xb_4966a492c36d
tags: ["bang shell command execution", "command approval checking", "gateway/bang_shell.py", "hermes_cli/bang_shell.py", "_hm_dispatch_idle_commands", "search"]
timestamp: 2026-09-24T10:26:36.427421+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Searched the hermes-agent codebase for bang shell command execution logic. Found the dispatch mechanism in gateway/run_inbound.py (_hm_dispatch_idle_commands) and function definitions duplicated in both gateway/bang_shell.py and hermes_cli/bang_shell.py, plus CLI integration in hermes_cli/cli_info_mixin.py. This reveals the architecture for executing shell commands prefixed with a bang character, including approval checking and execution.

## Facts
- gateway/run_inbound.py:1223 defines _hm_dispatch_idle_commands; at line 1255 imports check_bang_approval, is_bang_command, run_bang_command from gateway.bang_shell; dispatches at line 1347
- gateway/bang_shell.py defines is_bang_command (line 21), check_bang_approval (line 66), run_bang_command (line 82)
- hermes_cli/cli_info_mixin.py references bang_shell functions at lines 478-500 for CLI command execution
- hermes_cli/bang_shell.py defines is_bang_command (line 23), check_bang_approval (line 71), run_bang_command (line 100) with writer parameter
- Bang command flow: check is_bang_command(text) then check_bang_approval(command) then run_bang_command(command, cwd, timeout)

## Concepts
- bang shell command execution
- command approval checking
- gateway/bang_shell.py
- hermes_cli/bang_shell.py
- _hm_dispatch_idle_commands

## Files
- `gateway/run_inbound.py`
- `gateway/bang_shell.py`
- `hermes_cli/cli_info_mixin.py`
- `hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
