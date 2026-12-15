---
type: discovery
title: Inspect hermes executable entry point
description: examining the hermes shell script wrapper
resource: agentmemory://observation/obs_mvxvbsrg_d0fd98517cd1
tags: ["python environment isolation", "shell script wrapper", "git-based update recovery", "discovery"]
timestamp: 2026-11-01T13:31:04.920086+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 4
confidence: 1
---
# Summary

The user inspected the contents of the 'hermes' executable to understand how the environment is initialized. The script is a wrapper that ensures a clean Python environment and handles self-updating/recovery logic using git-based closures.

## Facts
- The 'hermes' command is a shell script wrapper that executes a specific Python 3.14.9 binary.
- The script manages environment variables by stripping PYTHONHOME and PYTHONPATH.
- It includes a complex _hermes_closure_repair function for handling update recovery via git metadata.
- The primary agent logic resides in /Users/davec/.hermes/hermes-agent.

## Concepts
- python environment isolation
- shell script wrapper
- git-based update recovery

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
