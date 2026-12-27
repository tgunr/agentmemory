---
type: FileRead
title: Regression test for quick-command $1/$@ argument substitution
description: test_quick_command_args.py — documents and locks a 2026-09-18 upstream refactor regression
resource: agentmemory://observation/obs_mu73sshs_d0ad12957817
tags: ["quick command argument substitution", "shell=True template expansion regression", "call-site regression lock tests", "fileread"]
timestamp: 2026-09-18T15:18:45.564358+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 7
confidence: 1
---
# Summary

Read a regression lock test that documents how a 2026-09-18 upstream refactor silently broke $1/$@ argument substitution for exec-type quick commands by running raw templates with shell=True. The test verifies the substitute_quick_command_args helper is wired into all three dispatch sites (tui_gateway/methods_tools.py, gateway/run_inbound.py, cli.py) and exercises placeholder substitution through a real /bin/sh, guarding against future refactors dropping the fix.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py (89 lines, 3256 bytes)
- Regression: upstream refactor HEAD 01382698fc removed shell argument substitution for exec-type quick commands; $1/$@ expanded to nothing under shell=True
- Shared helper hermes_cli.quick_command_args.substitute_quick_command_args must be wired into three dispatch sites
- Call site 1: tui_gateway/methods_tools.py — _dispatch_quick, import + substitute_quick_command_args(qc.get("command", ""), arg)
- Call site 2: gateway/run_inbound.py — _hm_run_exec_quick_command, substitute_quick_command_args(exec_cmd, ...)
- Call site 3: cli.py — _run_quick_command, substitute_quick_command_args(exec_cmd, user_args)
- Tests cover double-quoted, single-quoted, bare placeholders; $@ word splitting; empty arg passthrough; multiple placeholders; no-op when no placeholder present
- Call-site lock tests read source files and fail loudly if a refactor drops the patch

## Concepts
- quick command argument substitution
- shell=True template expansion regression
- call-site regression lock tests

## Files
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py`

_Importance: 7 · Confidence: 1_
