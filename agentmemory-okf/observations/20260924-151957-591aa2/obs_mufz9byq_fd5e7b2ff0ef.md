---
type: CommandRun
title: Desktop directory access denied
description: ls command on /Users/davec/Desktop/ returned Operation not permitted
resource: agentmemory://observation/obs_mufz9byq_fd5e7b2ff0ef
tags: ["macOS file system permissions", "terminal command execution", "ls directory listing", "commandrun"]
timestamp: 2026-09-24T20:21:34.799962+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

Attempted to list contents of /Users/davec/Desktop/ via terminal but received an Operation not permitted error, indicating macOS permissions restrictions blocking access to the Desktop directory. Despite the permission error, the command exited with code 0.

## Facts
- Command executed: ls -la /Users/davec/Desktop/
- Output: total 0 followed by ls: /Users/davec/Desktop/: Operation not permitted
- Exit code: 0
- Error field: null
- Timestamp: 2026-09-24T20:21:34.799962+00:00

## Concepts
- macOS file system permissions
- terminal command execution
- ls directory listing

## Files
- `/Users/davec/Desktop/`

_Importance: 4 · Confidence: 1_
