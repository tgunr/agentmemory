---
type: Error
title: Terminal command execution failed
description: Attempted to run ./script/run with invalid notify parameter
resource: agentmemory://observation/obs_mucgo1kw_e45b849f6f5d
tags: ["terminal command execution", "boolean type error", "error"]
timestamp: 2026-09-22T09:17:49.950977+00:00
source: agentmemory
session_id: 20260922_040220_927462
importance: 3
confidence: 1
---
# Summary

The attempt to execute the run script failed because the 'notify' parameter was passed as a string "False" instead of a boolean value. This prevented the terminal command from starting.

## Facts
- Command executed: ./script/run
- Error message: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match).
- Input provided "False" (string) instead of a boolean true/false.

## Concepts
- terminal command execution
- boolean type error

## Files
- `/Users/davec/Work/openwarp/script/run`

_Importance: 3 · Confidence: 1_
