---
type: Error
title: Command execution error: invalid notify format
description: Running okf_to_agentmemory.py via terminal
resource: agentmemory://observation/obs_mti5zgbt_ee0111587939
tags: ["argument type mismatch", "boolean vs string", "error"]
timestamp: 2026-09-01T04:25:41.221808+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 2
confidence: 1
---
# Summary

The attempt to run the memory compression script via the terminal failed because the 'notify' argument was provided as a string rather than a boolean value. This prevents the script from executing with the intended notification settings.

## Facts
- Command: python3 ~/.hermes/scripts/okf_to_agentmemory.py 2&>1 | tail -8
- Error message: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match).
- The 'notify' parameter was passed as the string "true" instead of a boolean true.

## Concepts
- argument type mismatch
- boolean vs string

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 2 · Confidence: 1_
