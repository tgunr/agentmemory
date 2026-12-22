---
type: FileRead
title: Read hermes-agent CLI command dispatch logic
description: Lines 3440-3503 of cli.py showing slash-command expansion and quick-command execution
resource: agentmemory://observation/obs_mto4lclw_1ccb594199a3
tags: ["CLI command dispatch / prefix expansion", "Merge conflict resolution markers", "User-defined quick commands (exec/alias)", "Subprocess execution with sanitized environment", "Output redaction for sensitive text", "fileread"]
timestamp: 2026-09-05T08:33:20.658020+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 5
confidence: 1
---
# Summary

Read a section of the Hermes CLI implementation showing slash-command prefix expansion logic and the _run_quick_command method. The code contains unresolved merge conflict markers around the command dispatch path. The quick-command exec path runs user-authored shell snippets with shell=True using a sanitized environment and redacts sensitive output, which is security-relevant since the process holds API keys.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/cli.py, offset 3440, limit 80
- Code handles slash-command prefix expansion with recursion guard against re-dispatching the same token
- Merge conflict markers present: ======= at line 3460 and >>>>>>> origin/main at line 3462
- _run_quick_command supports user-defined quick commands of type "alias" (re-dispatch) and "exec" (shell subprocess)
- Exec uses subprocess.run with shell=True, capture_output, text=True, timeout=30, encoding utf-8 with errors replace
- Environment is sanitized via build_subprocess_env() from tools.environments.local; comment notes process holds every API key
- Windows console flash suppressed via windows_hide_flags() referencing issue #56747
- Command output is redacted via redact_sensitive_text from agent.redact before printing

## Concepts
- CLI command dispatch / prefix expansion
- Merge conflict resolution markers
- User-defined quick commands (exec/alias)
- Subprocess execution with sanitized environment
- Output redaction for sensitive text

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
