---
type: CommandRun
title: Found _substitute and shlex.quote user_args patterns across cli.py, gateway/run.py, methods_tools.py
description: grep search for argument substitution and shell quoting in command execution paths
resource: agentmemory://observation/obs_mt34pn9a_7eaccef6315f
tags: ["shlex.quote shell argument quoting", "command argument substitution", "_substitute_quick_command_args", "commandrun"]
timestamp: 2026-08-21T15:53:31.387346+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A grep search across cli.py, gateway/run.py, and tui_gateway/methods_tools.py located user_args extraction and shell quoting logic. cli.py slices user_args from cmd_original and applies shlex.quote; gateway/run.py pulls user_args from event.get_command_args() and similarly quotes them. methods_tools.py defines _substitute_quick_command_args and invokes it at line 465, indicating command argument substitution and shell injection protection logic distributed across the codebase.

## Facts
- cli.py lines 12340, 12379, 12394: user_args = cmd_original[len(base_cmd):].strip(); lines 12344, 12346: shlex.quote(user_args) with "$1" and "$@"
- gateway/run.py lines 17253, 17732, 17769: user_args = event.get_command_args().strip(); lines 17736, 17738: shlex.quote(user_args) with "$1" and "$@"
- tui_gateway/methods_tools.py line 14: def _substitute_quick_command_args(cmd: str, arg: str) -> str; line 465: calls _substitute_quick_command_args

## Concepts
- shlex.quote shell argument quoting
- command argument substitution
- _substitute_quick_command_args

## Files
- `cli.py`
- `gateway/run.py`
- `tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
