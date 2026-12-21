---
type: Error
title: Terminal command fails with exit 126 due to missing shell init directory
description: Shell startup tries to cd into nonexistent /Users/davec/.joe before running the command
resource: agentmemory://observation/obs_mvtm3v1w_bc7e376b8df2
tags: ["bash startup profile", "exit code 126", "shell initialization failure", "python3 path lookup", "error"]
timestamp: 2026-10-29T14:01:53.393579+00:00
source: agentmemory
session_id: local-f6a0f6f638a2cbebc6857fe6f4c5e48159fc16c64173a5d76e8c8e2c7a0f7506
importance: 5
confidence: 1
---
# Summary

The terminal tool aborted with exit code 126 before the requested python3 lookup ran, because the bash startup file attempts to cd into the nonexistent directory /Users/davec/.joe. This means every terminal invocation using this shell profile will fail until that directory exists or the startup file is fixed. Worth fixing the profile (or creating the directory) since it blocks all shell-based work.

## Facts
- Command attempted: ls -la $(which python3) 2>&1 | head -2
- Exit code: 126
- Output/stderr: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- The failure originates in bash init (line 4), not from the ls/python3 lookup itself
- System bash is /opt/homebrew/bin/bash (Homebrew-installed bash on macOS, user davec)
- Tool hint suggested chmod +x, which is misleading — this is a cd failure, not a permission problem

## Concepts
- bash startup profile
- exit code 126
- shell initialization failure
- python3 path lookup

## Files
- `/opt/homebrew/bin/bash`
- `/Users/davec/.joe`

_Importance: 5 · Confidence: 1_
