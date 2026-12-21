---
type: CommandRun
title: basic-pitch pip install fails with dependency resolution error
description: /tmp/bp-venv virtual environment
resource: agentmemory://observation/obs_mtnccp21_3d5d0e90ccd4
tags: ["pip dependency resolution", "Python package installation", "virtual environment", "commandrun"]
timestamp: 2026-09-04T19:22:47.637195+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

Attempted to install basic-pitch into /tmp/bp-venv via pip, but dependency resolution exceeded the maximum depth and aborted. Because the command was piped through tail, the reported exit_code 0 is unreliable and the run should be treated as failed; basic_pitch is not importable. The instruction is to re-run without piping to obtain the true exit code and full output.

## Facts
- Command: /tmp/bp-venv/bin/pip install basic-pitch
- Error: dependency resolution exceeded maximum depth ("resolution-too-deep")
- Follow-up import test failed: ModuleNotFoundError: No module named 'basic_pitch'
- Pipeline exit_code 0 is from tail, not pip — actual command failed
- Hint: re-run without pipe to get real exit code; full output saved to file

## Concepts
- pip dependency resolution
- Python package installation
- virtual environment

## Files
- `/tmp/bp-venv/`

_Importance: 5 · Confidence: 1_
