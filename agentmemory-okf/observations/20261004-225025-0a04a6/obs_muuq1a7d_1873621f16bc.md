---
type: CommandRun
title: Verification script failure under restricted environment
description: Running hermes-verify-realrun.py with env -i
resource: agentmemory://observation/obs_muuq1a7d_1873621f16bc
tags: ["environment isolation", "bootstrap process", "exit code 127", "shell environment variables", "commandrun"]
timestamp: 2026-10-05T03:59:55.366311+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A verification script was run in a highly constrained environment to test bootstrap behavior. The test failed because the environment setup triggered errors regarding the HOME directory and the bootstrap process returned a 127 exit code.

## Facts
- The command was executed using env -i to provide a minimal environment
- The script failed with 'env: HOME: No such file or directory' error
- The bootstrap.py execution returned exit code 127
- Security scan flagged high risk due to nested executable body complexity

## Concepts
- environment isolation
- bootstrap process
- exit code 127
- shell environment variables

## Files
- `/tmp/hermes-verify-realrun.py`

_Importance: 5 · Confidence: 1_
