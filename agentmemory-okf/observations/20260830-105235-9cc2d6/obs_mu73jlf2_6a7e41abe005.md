---
type: file_edit
title: Add local import to exec quick command handler
description: methods_tools.py exec type block
resource: agentmemory://observation/obs_mu73jlf2_6a7e41abe005
tags: ["function-local import", "NameError", "sys.modules", "TUI server", "slash worker", "hermes_cli.quick_command_args", "file_edit"]
timestamp: 2026-09-18T15:11:36.492750+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A patch inserted a function-local import of substitute_quick_command_args into the exec-type quick command handler in methods_tools.py. The import is needed because this handler gets re-bound into server.py's globals by the slash worker, where the module-level name would otherwise be absent causing a NameError; a local import resolves via sys.modules at call time. Lint passed successfully.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py inside the qc.get("type") == "exec" block
- Added function-local import: from hermes_cli.quick_command_args import substitute_quick_command_args
- Added comments explaining the import avoids a NameError when the handler is re-bound into server.py's globals by the slash worker where the module-level name is absent
- Local import resolves via sys.modules at call time
- Lint status: ok, no output
- Diff added 4 lines (2 comments + import line + 1 blank/context line)

## Concepts
- function-local import
- NameError
- sys.modules
- TUI server
- slash worker
- hermes_cli.quick_command_args

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
