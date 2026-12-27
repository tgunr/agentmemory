---
type: CommandRun
title: Inspected quick command dispatch logic in gateway
description: Viewed _hm_dispatch_quick_and_plugin_commands and checked for existing helper tests
resource: agentmemory://observation/obs_mu72wagw_f678870c7dd0
tags: ["quick command dispatch", "plugin slash command handler", "gateway run_inbound.py", "commandrun"]
timestamp: 2026-09-18T14:53:29.214176+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The user inspected the gateway dispatch caller for quick and plugin commands in gateway/run_inbound.py to understand how slash commands are handled before agent dispatch. They also verified existing helper test files exist for quick commands. This matters because quick commands (exec/alias) bypass the agent loop entirely and have separate access control, and plugin commands are dispatched through a separate handler registry.

## Facts
- Method _hm_dispatch_quick_and_plugin_commands is in gateway/run_inbound.py around lines 1015-1060
- Quick commands bypass agent loop and make no LLM call; handled types are 'exec' and 'alias'
- 'exec' type runs shell command via _hm_run_exec_quick_command; 'alias' rewrites command via _hm_expand_alias_quick_command
- Access control applied via _check_slash_access before executing quick commands
- Plugin slash commands dispatched via get_plugin_command_handler from hermes_cli.plugins; underscores normalized to hyphens
- Existing test files found: test_local_quickstart.py and test_quick_commands.py

## Concepts
- quick command dispatch
- plugin slash command handler
- gateway run_inbound.py

## Files
- `gateway/run_inbound.py`
- `tests/hermes_cli/test_quick_commands.py`
- `tests/hermes_cli/test_local_quickstart.py`

_Importance: 5 · Confidence: 1_
