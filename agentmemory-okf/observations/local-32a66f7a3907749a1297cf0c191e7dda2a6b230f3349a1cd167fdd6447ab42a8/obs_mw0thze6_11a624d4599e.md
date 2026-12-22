---
type: CommandRun
title: Terminal command failed with exit 126 on missing .joe directory
description: Ran a minimal Python smoke test; shell startup failed before the command completed
resource: agentmemory://observation/obs_mw0thze6_11a624d4599e
tags: ["terminal smoke test", "shell startup error", "exit code 126", "PYTHONPATH", "commandrun"]
timestamp: 2026-11-03T15:03:12.746440+00:00
source: agentmemory
session_id: local-32a66f7a3907749a1297cf0c191e7dda2a6b230f3349a1cd167fdd6447ab42a8
importance: 2
confidence: 1
---
# Summary

A minimal terminal smoke test failed before producing useful output because the shell tried to change into /Users/davec/.joe, which does not exist. This points to a shell startup or environment issue rather than the Python snippet itself.

## Facts
- Command attempted: PYTHONPATH set empty and a trivial Python pass expression, piped to tail -2.
- Shell reported: cd: /Users/davec/.joe: No such file or directory.
- Exit code was 126, indicating the command was found but not executable or startup failure.
- Tool hint suggested chmod +x or invoking via an interpreter if it is a script.

## Concepts
- terminal smoke test
- shell startup error
- exit code 126
- PYTHONPATH

## Files
- `/Users/davec/.joe`

_Importance: 2 · Confidence: 1_
