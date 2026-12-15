---
type: Error
title: Terminal command timeout
description: Execution of echo/whoami chain failed due to timeout
resource: agentmemory://observation/obs_mxo6y4jk_57fd18fb75e6
tags: ["command timeout", "exit code 124", "terminal execution", "error"]
timestamp: 2026-12-15T04:18:05.312594+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to run multiple commands but exceeded the 30-second timeout threshold. The execution was terminated by the system before completion, resulting in exit code 124.

## Facts
- Command: /bin/echo ext-echo-ok; /usr/bin/whoami; echo done
- Exit code 124 indicates a timeout occurred
- Tool-specified timeout was 30 seconds
- Workdir was /tmp

## Concepts
- command timeout
- exit code 124
- terminal execution

_Importance: 3 · Confidence: 1_
