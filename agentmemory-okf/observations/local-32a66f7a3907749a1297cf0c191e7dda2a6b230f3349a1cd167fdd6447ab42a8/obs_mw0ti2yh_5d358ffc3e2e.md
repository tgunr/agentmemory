---
type: CommandRun
title: Shell command failed with exit code 126 due to missing .joe directory
description: Terminal command `/bin/sh -c 'echo hi' 2&>1 | tail -2` failed during shell initialization
resource: agentmemory://observation/obs_mw0ti2yh_5d358ffc3e2e
tags: ["shell command execution", "exit code 126", "bash initialization", "shell startup profile", "command not executable", "commandrun"]
timestamp: 2026-11-03T15:03:17.365179+00:00
source: agentmemory
session_id: local-32a66f7a3907749a1297cf0c191e7dda2a6b230f3349a1cd167fdd6447ab42a8
importance: 3
confidence: 1
---
# Summary

A simple terminal command to echo "hi" failed with exit code 126 because bash (invoked via /opt/homebrew/bin/bash) attempted to cd to /Users/davec/.joe during shell initialization, but that directory does not exist. The exit code 126 indicates the command was found but could not be executed, pointing to either a permissions issue or broken shell startup configuration. This matters because environment/profile issues can prevent even basic commands from running.

## Facts
- Command executed: /bin/sh -c 'echo hi' 2&>1 | tail -2
- Error message: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- Exit code: 126
- Hint: file found but not executable; suggests chmod +x or invoking via interpreter
- Likely cause: shell startup/profile references non-existent /Users/davec/.joe directory

## Concepts
- shell command execution
- exit code 126
- bash initialization
- shell startup profile
- command not executable

## Files
- `/Users/davec/.joe`

_Importance: 3 · Confidence: 1_
