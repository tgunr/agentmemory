---
type: CommandRun
title: Bash login shell fails to cd to missing .joe directory
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mw0tfkf4_90dbca31f9ec
tags: ["bash login shell", "shell startup files", "cd directory not found error", "commandrun"]
timestamp: 2026-11-03T15:01:20.029861+00:00
source: agentmemory
session_id: local-32a66f7a3907749a1297cf0c191e7dda2a6b230f3349a1cd167fdd6447ab42a8
importance: 2
confidence: 1
---
# Summary

A terminal command launched a login bash shell to run echo hi, but the shell's initialization attempted to change directory to /Users/davec/.joe, which does not exist. The error was emitted on stderr, merged into stdout via 2>&1, and captured by head -3, while the intended echo output was not visible. The exit code remained 0, indicating the failed cd did not terminate the shell session.

## Facts
- Executed command: /bin/bash -l -c 'echo hi' 2>&1 | head -3
- Error output: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- Exit code: 0 despite the cd failure appearing in the captured output
- No stdout from echo hi was captured; head -3 received only the stderr error message

## Concepts
- bash login shell
- shell startup files
- cd directory not found error

_Importance: 2 · Confidence: 1_
