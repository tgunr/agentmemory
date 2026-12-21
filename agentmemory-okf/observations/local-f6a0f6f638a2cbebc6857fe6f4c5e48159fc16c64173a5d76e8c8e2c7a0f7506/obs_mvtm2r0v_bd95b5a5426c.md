---
type: CommandRun
title: Terminal command returned bash cd error
description: Running echo/head via terminal produced a shell startup path error
resource: agentmemory://observation/obs_mvtm2r0v_bd95b5a5426c
tags: ["terminal command execution", "bash shell startup", "cd path error", "commandrun"]
timestamp: 2026-10-29T14:01:01.516336+00:00
source: agentmemory
session_id: local-f6a0f6f638a2cbebc6857fe6f4c5e48159fc16c64173a5d76e8c8e2c7a0f7506
importance: 1
confidence: 1
---
# Summary

A terminal command was run to print and capture a separator line, but bash reported that it could not change to /Users/davec/.joe during startup. The command still exited successfully, so the failure appears to be an environment or shell startup issue rather than a command failure.

## Facts
- Command: echo "---" 2>&1 | head -1
- Output contained only: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- Exit code was 0; the expected separator output was not shown

## Concepts
- terminal command execution
- bash shell startup
- cd path error

## Files
- `/Users/davec/.joe`

_Importance: 1 · Confidence: 1_
