---
type: Error
title: Terminal command failed due to notify parameter type mismatch
description: Background command invocation with invalid notify value
resource: agentmemory://observation/obs_mti8bilu_22d29b46b240
tags: ["terminal tool parameter validation", "background process execution", "error"]
timestamp: 2026-09-01T05:31:03.278369+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 2
confidence: 1
---
# Summary

The terminal tool rejected the background command because the notify argument was provided as the string "true" rather than a JSON boolean. The command itself (fetch_all.py) was never executed; the fix is to pass notify as a boolean or omit it.

## Facts
- Command attempted: python3 /tmp/abacus-export/fetch_all.py
- background was set to true
- notify was passed as string "true" instead of boolean true
- Error: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match)

## Concepts
- terminal tool parameter validation
- background process execution

## Files
- `/tmp/abacus-export/fetch_all.py`

_Importance: 2 · Confidence: 1_
