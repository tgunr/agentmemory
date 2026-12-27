---
type: CommandRun
title: Attempted listing of missing Hermes script directory
description: Shell command checked ~/.hermes/hermes-agent/script/ and reported the path does not exist.
resource: agentmemory://observation/obs_mug0g32h_7a2bf7229f9e
tags: ["shell command execution", "filesystem path verification", "Hermes agent script directory", "commandrun"]
timestamp: 2026-09-24T20:54:49.478502+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

The terminal command tried to list the contents of a Hermes agent script directory under the current user's home directory. The path does not exist, so the inspection failed to retrieve any files. The zero exit code likely reflects the final head command in the pipeline rather than success of the ls operation.

## Facts
- Command run: ls -la ~/.hermes/hermes-agent/script/ 2>&1 | head -20
- Output was: ls: /Users/davec/.hermes/hermes-agent/script/: No such file or directory
- Reported exit_code was 0 despite the missing directory error.

## Concepts
- shell command execution
- filesystem path verification
- Hermes agent script directory

## Files
- `/Users/davec/.hermes/hermes-agent/script/`

_Importance: 2 · Confidence: 1_
