---
type: CommandRun
title: Grep reveals command dispatch and subprocess execution patterns
description: Searched Hermes agent codebase for subprocess and command.dispatch usage
resource: agentmemory://observation/obs_mtokby78_e6051c4b5aaf
tags: ["command.dispatch", "subprocess execution", "quick_commands", "command dispatch pipeline stages", "commandrun"]
timestamp: 2026-09-05T15:53:55.927593+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A grep command searched four Hermes agent Python files for subprocess execution and command dispatch patterns. The results confirm that command.dispatch uses a staged pipeline starting with _dispatch_quick, which executes configured quick commands via subprocess.run with shell=True. Additional subprocess.run usage exists in the CLI module, indicating command execution is a core capability across both the TUI gateway and CLI layers.

## Facts
- methods_tools.py line 487 defines _dispatch_quick which loads quick_commands config and executes via subprocess.run with shell=True at line 498
- methods_tools.py line 840 registers command.dispatch via @method decorator
- methods_tools.py line 846 shows command.dispatch stages tuple: (_dispatch_quick, _dispatch_plugin, _dispatch_bundle, _dispatch_skill, _SLASH_BUILTINS.get(name))
- methods_tools.py line 175 shows shared subprocess.run helper with UTF-8 + lossy decode kwargs
- hermes_cli/main.py lines 1127 and 1200 contain subprocess.run calls with timeout parameters
- quick_commands catalog function _catalog_quick_commands defined at line 368, loaded from config at line 369

## Concepts
- command.dispatch
- subprocess execution
- quick_commands
- command dispatch pipeline stages

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `~/.hermes/hermes-agent/hermes_cli/main.py`

_Importance: 5 · Confidence: 1_
