---
type: CommandRun
title: Located substitute_quick_command_args usages and encoding test requirements
description: Searched gateway code and inspected test_subprocess_encoding.py lines 105-130
resource: agentmemory://observation/obs_mu73gkot_21077bfaea1e
tags: ["substitute_quick_command_args", "quick-command exec dispatch via command.dispatch", "subprocess.run encoding utf-8 errors replace", "#53137", "commandrun"]
timestamp: 2026-09-18T15:09:15.578924+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A terminal command searched for substitute_quick_command_args usages across gateway/run_inbound.py and tui_gateway/methods_tools.py, then printed encoding test body lines 105-130. The results confirm the function is used in both files to substitute quick command arguments into exec_cmd, and that the test suite requires the quick-command exec dispatch path to call subprocess.run with encoding="utf-8" and errors="replace" per issue #53137.

## Facts
- substitute_quick_command_args is imported at tui_gateway/methods_tools.py line 12 and used at line 500: exec_cmd = substitute_quick_command_args(qc.get("command", ""), arg)
- substitute_quick_command_args is imported and called in gateway/run_inbound.py lines 1039-1040
- Test tests/tui_gateway/test_subprocess_encoding.py verifies quick-command exec path via command.dispatch passes encoding="utf-8" and errors="replace" to subprocess.run (#53137)
- The test asserts subprocess.run is invoked for quick-command exec with kwargs encoding="utf-8" and errors="replace"

## Concepts
- substitute_quick_command_args
- quick-command exec dispatch via command.dispatch
- subprocess.run encoding utf-8 errors replace
- #53137

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `~/.hermes/hermes-agent/tests/tui_gateway/test_subprocess_encoding.py`

_Importance: 5 · Confidence: 1_
