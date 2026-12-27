---
type: CommandRun
title: Gateway bang shell test file not found
description: tests/gateway/test_bang_shell.py missing in hermes-agent repo
resource: agentmemory://observation/obs_mugda8ja_954353991cb1
tags: ["test file missing", "bang shell mode", "pytest", "commandrun"]
timestamp: 2026-09-25T02:54:11.630766+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

The command attempted to locate and run tests/gateway/test_bang_shell.py, but that file is absent from the repository. Only the hermes_cli variant test_bang_shell_mode.py exists. Because ls failed on the missing file, the chained pytest invocation never ran.

## Facts
- tests/gateway/test_bang_shell.py does not exist at ~/.hermes/hermes-agent
- tests/hermes_cli/test_bang_shell_mode.py exists (11938 bytes, Sep 23 07:47, davec staff)
- pytest was not executed because ls exited non-zero due to the missing gateway test file

## Concepts
- test file missing
- bang shell mode
- pytest

## Files
- `tests/gateway/test_bang_shell.py`
- `tests/hermes_cli/test_bang_shell_mode.py`

_Importance: 4 · Confidence: 1_
