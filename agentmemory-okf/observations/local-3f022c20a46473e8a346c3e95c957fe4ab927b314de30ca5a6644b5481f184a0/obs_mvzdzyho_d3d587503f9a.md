---
type: CommandRun
title: Terminal command failed due to missing .joe directory
description: Attempted to print $SHELL and the bash version; exited with code 126
resource: agentmemory://observation/obs_mvzdzyho_d3d587503f9a
tags: ["bash startup script", "exit code 126", "shell initialization", "Homebrew bash", "missing directory", "commandrun"]
timestamp: 2026-11-02T15:01:31.351059+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 4
confidence: 1
---
# Summary

A terminal command intended to print $SHELL and the first line of /bin/bash --version failed with exit code 126. The only output was a bash error at /opt/homebrew/bin/bash line 4 trying to cd to /Users/davec/.joe, which does not exist. The expected shell/version information was not produced, indicating a shell startup or environment problem rather than a successful version check.

## Facts
- Ran terminal command: echo $SHELL && /bin/bash --version | head -1
- Captured output was: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- Exit code was 126; no shell path or bash version output was captured

## Concepts
- bash startup script
- exit code 126
- shell initialization
- Homebrew bash
- missing directory

## Files
- `/Users/davec/.joe`
- `/opt/homebrew/bin/bash`

_Importance: 4 · Confidence: 1_
