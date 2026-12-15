---
type: CommandRun
title: Search for path validation error messages
description: grep command to find specific error strings in the codebase
resource: agentmemory://observation/obs_mxnshwyk_622dfc7954e7
tags: ["path validation", "absolute path requirement", "session policy", "commandrun"]
timestamp: 2026-12-14T21:33:34.364748+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The user searched the codebase for a specific error message regarding absolute paths. This identified that the session policy enforces absolute path requirements for the 'cwd' field in gateway/session_policy.py.

## Facts
- Command executed: grep -rn "must be an absolute path to an existing directory" /Users/davec/.hermes/hermes-agent --include=*.py | head -10
- Matches found in /Users/davec/.hermes/hermes-agent/gateway/session_policy.py at lines 498 and 504
- The error message is triggered by a _refuse call for the 'cwd' parameter

## Concepts
- path validation
- absolute path requirement
- session policy

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/session_policy.py`

_Importance: 4 · Confidence: 1_
