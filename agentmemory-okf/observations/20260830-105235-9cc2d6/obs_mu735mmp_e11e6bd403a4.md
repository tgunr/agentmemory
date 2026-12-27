---
type: file_edit
title: Added argument substitution to exec quick commands
description: tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mu735mmp_e11e6bd403a4
tags: ["quick command argument substitution", "subprocess command execution", "sanitized environment for subprocess", "file_edit"]
timestamp: 2026-09-18T15:00:44.879231+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A patch updated the exec branch of quick command handling so that command arguments are substituted via substitute_quick_command_args before being passed to subprocess.run. Previously the raw command string was executed directly. The change ensures exec quick commands receive their argument substitutions while maintaining the sanitized subprocess environment and output redaction.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py at line ~497
- Inserted exec_cmd = substitute_quick_command_args(qc.get("command", ""), arg) before subprocess.run
- subprocess.run now uses exec_cmd instead of qc.get("command", "")
- Lint status passed with no output
- Environment sanitization comment retained; build_subprocess_env() unchanged

## Concepts
- quick command argument substitution
- subprocess command execution
- sanitized environment for subprocess

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
