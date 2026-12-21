---
type: discovery
title: Bash shell startup fails: cd to missing ~/.joe directory
description: Running a trivial `echo hello` through bash -lc surfaces a startup error and exit 126
resource: agentmemory://observation/obs_mvjm8tpr_1fada08efdef
tags: ["bash login shell startup files", "bash profile error", "exit code 126", "shell environment troubleshooting", "missing directory cd failure", "discovery"]
timestamp: 2026-10-22T14:08:03.067950+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261022_090030
importance: 4
confidence: 1
---
# Summary

A minimal `bash -lc 'echo hello'` invocation produced no output and returned exit 126 because a login-shell startup file (around line 4) attempts `cd /Users/davec/.joe`, a directory that no longer exists on this machine. The tool hint for 126 is misleading here (not an executable-permission issue) — the real root cause is the failing cd in the bash profile/rc. This matters because every `bash -lc` terminal command will emit this error and can abort the command before user code runs.

## Facts
- Command executed: bash -lc 'echo hello' 2>&1 | head -3
- Output: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- Exit code 126; expected stdout (echo hello) was not produced because the pipeline failed
- homebrew bash is at /opt/homebrew/bin/bash
- Failure originates in a login-shell startup file (line 4) that changes directory into /Users/davec/.joe, which does not exist

## Concepts
- bash login shell startup files
- bash profile error
- exit code 126
- shell environment troubleshooting
- missing directory cd failure

## Files
- `/Users/davec/.joe`
- `/opt/homebrew/bin/bash`

_Importance: 4 · Confidence: 1_
