---
type: CommandRun
title: grep finds shlex usage in _substitute_quick_command_args
description: Searched methods_tools.py for arg quoting patterns
resource: agentmemory://observation/obs_mt37fflq_0b367a12ab3a
tags: ["shell argument quoting", "shlex.quote", "shell injection prevention", "commandrun"]
timestamp: 2026-08-21T17:09:33.755289+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched for argument substitution and shell quoting patterns in methods_tools.py. It confirmed that _substitute_quick_command_args uses shlex.quote to safely quote command arguments at line 23, with the import at line 22. This verifies shell injection protection in the quick command argument substitution logic.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Function _substitute_quick_command_args defined at line 14
- import shlex at line 22
- shlex.quote(arg) called at line 23
- grep exit code 0, all patterns found

## Concepts
- shell argument quoting
- shlex.quote
- shell injection prevention

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
