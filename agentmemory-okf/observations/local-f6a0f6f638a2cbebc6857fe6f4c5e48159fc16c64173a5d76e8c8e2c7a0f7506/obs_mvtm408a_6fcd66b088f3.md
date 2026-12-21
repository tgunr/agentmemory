---
type: CommandRun
title: Python print command failed with exit 126
description: Terminal execution of a one-liner encountered a shell cd error
resource: agentmemory://observation/obs_mvtm408a_6fcd66b088f3
tags: ["terminal command execution", "shell startup error", "exit code 126", "pipe and stderr redirection", "commandrun"]
timestamp: 2026-10-29T14:02:00.102760+00:00
source: agentmemory
session_id: local-f6a0f6f638a2cbebc6857fe6f4c5e48159fc16c64173a5d76e8c8e2c7a0f7506
importance: 3
confidence: 1
---
# Summary

The terminal ran a simple Python one-liner piped to tail, but bash reported a failed cd to /Users/davec/.joe on line 4 before producing the expected Python output. The nonzero exit 126 and shell error indicate an environment or shell startup problem rather than the Python command itself succeeding.

## Facts
- Command executed: /opt/homebrew/bin/python3 -c 'print(1)' 2>&1 | tail -2
- Output contained: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- Exit code was 126, indicating the command was found but not executable or could not be run.
- Tool hint said Exit 126: the file was found but is not executable — `chmod +x` it or invoke it via its interpreter (e.g. `bash script.sh`).

## Concepts
- terminal command execution
- shell startup error
- exit code 126
- pipe and stderr redirection

## Files
- `/Users/davec/.joe`

_Importance: 3 · Confidence: 1_
