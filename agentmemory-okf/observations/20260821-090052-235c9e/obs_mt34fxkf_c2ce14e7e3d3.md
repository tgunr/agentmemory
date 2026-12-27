---
type: file_write
title: Added _substitute_quick_command_args helper to methods_tools.py
description: Wrote 844 bytes to /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt34fxkf_c2ce14e7e3d3
tags: ["shell placeholder substitution", "quick commands", "shlex.quote", "quick_commands exec paths", "file_write"]
timestamp: 2026-08-21T15:45:58.184236+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Wrote a Python helper that substitutes $1/$@ placeholders in quick command strings with shell-quoted user arguments. This ensures args actually reach scripts when executed via create_subprocess_shell or subprocess.run(shell=True), where shell positional expansion would otherwise produce empty values. The write succeeded with lint passing, though a warning notes the file was previously read only partially.

## Facts
- Function _substitute_quick_command_args(cmd: str, arg: str) -> str replaces $1/$@ placeholders with shlex.quote(arg)
- Used by command.dispatch and _handle_message quick_commands exec paths so user prompts reach scripts instead of expanding to empty
- 844 bytes written, dirs created, verified, lint status ok
- Warning: file was previously read with offset/limit pagination (partial view); full file should be re-read before overwriting

## Concepts
- shell placeholder substitution
- quick commands
- shlex.quote
- quick_commands exec paths

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
