---
type: file_edit
title: Added quick command argument substitution before subprocess.run
description: tui_gateway/methods_tools.py command execution path
resource: agentmemory://observation/obs_mt34eymp_6a587af85b4f
tags: ["command argument substitution", "subprocess execution", "quick command args", "file_edit"]
timestamp: 2026-08-21T15:45:12.910555+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A patch edited methods_tools.py so that the command string passed to subprocess.run is now processed through _substitute_quick_command_args with the arg parameter. This enables dynamic argument substitution into quick commands before execution. The change is localized to the subprocess call block around line 449.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Wrapped qc.get("command", "") with _substitute_quick_command_args(qc.get("command", ""), arg)
- Patch succeeded; lint status ok
- Warning: file was last read with pagination; re-read whole file before overwriting

## Concepts
- command argument substitution
- subprocess execution
- quick command args

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
