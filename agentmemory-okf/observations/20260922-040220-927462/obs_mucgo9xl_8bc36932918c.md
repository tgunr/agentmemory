---
type: Error
title: Terminal command execution failed
description: Failed to run ./script/run due to invalid notify parameter
resource: agentmemory://observation/obs_mucgo9xl_8bc36932918c
tags: ["command line arguments", "boolean type error", "error"]
timestamp: 2026-09-22T09:18:00.774189+00:00
source: agentmemory
session_id: 20260922_040220_927462
importance: 3
confidence: 1
---
# Summary

The attempt to execute the run script failed because the 'notify' argument was passed as a string "True" instead of a boolean value. This prevents the command from starting in the terminal.

## Facts
- Command attempted: ./script/run
- Error message: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match).
- The input provided "True" (string) instead of a boolean true.

## Concepts
- command line arguments
- boolean type error

## Files
- `/Users/davec/Work/openwarp/script/run`

_Importance: 3 · Confidence: 1_
