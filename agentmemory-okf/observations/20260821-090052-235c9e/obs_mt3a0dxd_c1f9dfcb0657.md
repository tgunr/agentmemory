---
type: FileRead
title: Read cli.py quick command execution logic
description: Lines 12325-12344 of /Users/davec/.hermes/hermes-agent/cli.py
resource: agentmemory://observation/obs_mt3a0dxd_c1f9dfcb0657
tags: ["CLI command handling", "Quick commands / shortcuts", "shlex.quote shell escaping", "subprocess command execution", "fileread"]
timestamp: 2026-08-21T18:21:50.588422+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read a 20-line slice of a large CLI agent file (21k lines) showing the quick command dispatch logic. The code handles user-defined shortcut commands that execute shell commands directly without LLM involvement, safely quoting arguments via shlex. Output was truncated, indicating more implementation details remain at higher offsets.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/cli.py
- File size: 999,932 bytes, 21,456 total lines
- Read offset: 12325, limit: 20, output truncated
- Code checks user-defined quick_commands from config that bypass agent loop with no LLM call
- Quick commands of type "exec" run via subprocess with $1 placeholder substituted using shlex.quote(user_args)
- User args extracted from cmd_original after base command
- Next read should use offset=12345 to continue

## Concepts
- CLI command handling
- Quick commands / shortcuts
- shlex.quote shell escaping
- subprocess command execution

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 4 · Confidence: 1_
