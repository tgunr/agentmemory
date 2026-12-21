---
type: CommandRun
title: Terminal command failed on missing .joe directory
description: A python3 /dev/null piped command exited with code 126 due a bash cd error
resource: agentmemory://observation/obs_mvtm3smv_0621bdd3516e
tags: ["terminal command", "bash cd error", "working directory", "exit code 126", "shell startup", "commandrun"]
timestamp: 2026-10-29T14:01:50.260587+00:00
source: agentmemory
session_id: local-f6a0f6f638a2cbebc6857fe6f4c5e48159fc16c64173a5d76e8c8e2c7a0f7506
importance: 2
confidence: 1
---
# Summary

A terminal command using python3 on /dev/null and piped to tail produced a bash error that the shell could not change to /Users/davec/.joe. The command exited with code 126, indicating an environment or startup/working-directory issue rather than a successful Python result.

## Facts
- Command run: /usr/bin/python3 /dev/null 2>&1 | tail -2
- Observed output: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- Exit code was 126.
- The tool hint described exit 126 as a file being found but not executable, suggesting invoking via an interpreter or chmod +x, though the visible error is a failed directory change.

## Concepts
- terminal command
- bash cd error
- working directory
- exit code 126
- shell startup

## Files
- `/Users/davec/.joe`
- `/dev/null`

_Importance: 2 · Confidence: 1_
