---
type: CommandRun
title: Quick command dispatch stages located in hermes-agent gateway
description: grep results from tui_gateway/methods_tools.py and hermes_cli/bang_shell.py
resource: agentmemory://observation/obs_mtoktozk_975efdcb736c
tags: ["command.dispatch", "quick command substitution", "dispatch pipeline stages", "shell=True intentional", "hermes-agent", "commandrun"]
timestamp: 2026-09-05T16:07:43.792150+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The developer searched the hermes-agent codebase for quick command argument substitution and command.dispatch implementation. Results show tui_gateway/methods_tools.py defines command.dispatch with a multi-stage dispatch pipeline including _dispatch_quick, which substitutes quick command args before execution. hermes_cli/bang_shell.py confirms shell=True usage is intentional to match quick_commands behavior for human-typed terminal input.

## Facts
- `command.dispatch` method defined at line 840 in tui_gateway/methods_tools.py
- Dispatch stages pipeline at line 846: (_dispatch_quick, _dispatch_plugin, _dispatch_bundle, _dispatch_skill, slash builtins)
- `_substitute_quick_command_args` at line 465; called at line 497 inside `_dispatch_quick`
- `_dispatch_quick` function at line 487 with signature (rid, params, session, name, arg)
- `_exec_out` at line 157 handles command.dispatch display-only results
- `_capture_run_kwargs` at line 162 captures timeout kwargs
- hermes_cli/bang_shell.py line 93 reuses quick_commands sanitizer and local terminal backend
- hermes_cli/bang_shell.py line 117: shell=True intentional to match quick_commands for human-typed input

## Concepts
- command.dispatch
- quick command substitution
- dispatch pipeline stages
- shell=True intentional
- hermes-agent

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `~/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
