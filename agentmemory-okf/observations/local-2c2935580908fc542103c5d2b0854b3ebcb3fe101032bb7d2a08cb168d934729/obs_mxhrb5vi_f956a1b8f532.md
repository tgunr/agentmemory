---
type: Search
title: Located substitute_quick_command_args usages in hermes-agent
description: grep search across gateway, cli, and quick_commands modules
resource: agentmemory://observation/obs_mxhrb5vi_f956a1b8f532
tags: ["substitute_quick_command_args", "code grep search", "Python module imports", "search"]
timestamp: 2026-12-10T16:13:42.654064+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

The agent ran a grep search to find all references to substitute_quick_command_args in the hermes-agent codebase. It confirmed the function lives in hermes_cli/quick_commands.py and is consumed by gateway/run_inbound_hooks.py and cli.py, with identical references present in the committed HEAD version.

## Facts
- Function substitute_quick_command_args defined in hermes_cli/quick_commands.py:17 and exported via __all__ at line 14
- Imported and used in gateway/run_inbound_hooks.py at lines 24 and 266-267
- Imported and used in cli.py at lines 1253-1254
- HEAD version confirms the same imports and usage at lines 24 and 266
- Exit code 0, no error; command completed in 398ms

## Concepts
- substitute_quick_command_args
- code grep search
- Python module imports

## Files
- `gateway/run_inbound_hooks.py`
- `cli.py`
- `hermes_cli/quick_commands.py`

_Importance: 3 · Confidence: 1_
