---
type: Error
title: test-speech command crashed with SIGTRAP
description: Execution of /tmp/categorize-panel/test-speech failed
resource: agentmemory://observation/obs_mwzfpcuk_a1396515cc01
tags: ["SIGTRAP", "test-speech", "crash debugging", "error"]
timestamp: 2026-11-27T20:28:58.316975+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The test-speech executable terminated abnormally with exit code 133, indicating a SIGTRAP (Trace/BPT trap). This suggests the process hit a breakpoint, assertion, or debugger trap rather than completing normally.

## Facts
- Command: /tmp/categorize-panel/test-speech
- Exit code: 133 (SIGTRAP / Trace/BPT trap: 5)
- Duration: 1464 ms
- No standard output was captured beyond the shell trap message

## Concepts
- SIGTRAP
- test-speech
- crash debugging

## Files
- `/tmp/categorize-panel/test-speech`

_Importance: 5 · Confidence: 1_
