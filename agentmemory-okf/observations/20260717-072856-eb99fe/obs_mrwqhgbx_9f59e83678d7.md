---
type: CommandRun
title: Located python3 via which command
description: Terminal check resolving python3 to a pyenv shim
resource: agentmemory://observation/obs_mrwqhgbx_9f59e83678d7
tags: ["pyenv", "Python interpreter resolution", "PATH shims", "commandrun"]
timestamp: 2026-07-22T23:48:55.145988+00:00
source: agentmemory
session_id: 20260717_072856_eb99fe
importance: 1
confidence: 1
---
# Summary

The agent ran a simple environment check to confirm the Python 3 interpreter path. The resolution pointed to a pyenv-managed shim rather than a system binary, indicating the active Python version is controlled by pyenv. This matters for any subsequent installs or script execution, since commands will use the pyenv-selected version.

## Facts
- Command executed: which python3
- Output resolved to /Users/davec/.pyenv/shims/python3
- Exit code 0, no error output
- The python3 binary is provided by pyenv shims on the user's PATH

## Concepts
- pyenv
- Python interpreter resolution
- PATH shims

## Files
- `/Users/davec/.pyenv/shims/python3`

_Importance: 1 · Confidence: 1_
