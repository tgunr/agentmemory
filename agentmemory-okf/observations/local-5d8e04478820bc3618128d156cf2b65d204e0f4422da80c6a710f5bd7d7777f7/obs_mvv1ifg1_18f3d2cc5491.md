---
type: CommandRun
title: Terminal command execution error
description: Attempted to run echo via pipe to tail
resource: agentmemory://observation/obs_mvv1ifg1_18f3d2cc5491
tags: ["shell error", "bash configuration", "exit code 126", "commandrun"]
timestamp: 2026-10-30T14:00:53.419874+00:00
source: agentmemory
session_id: local-5d8e04478820bc3618128d156cf2b65d204e0f4422da80c6a710f5bd7d7777f7
importance: 2
confidence: 1
---
# Summary

An attempt to run a simple shell command failed due to a pre-existing error in the shell environment configuration. The error indicates a non-existent directory being accessed in a shell startup script or profile.

## Facts
- Command executed: echo "hi" 2>&1 | tail -2
- Exit code: 126
- Error message: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory

## Concepts
- shell error
- bash configuration
- exit code 126

_Importance: 2 · Confidence: 1_
