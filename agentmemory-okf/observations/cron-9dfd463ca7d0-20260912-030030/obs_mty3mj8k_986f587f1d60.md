---
type: Error
title: Terminal command failed due to invalid notify argument
description: Execution of mirror-okf.sh script
resource: agentmemory://observation/obs_mty3mj8k_986f587f1d60
tags: ["command line arguments", "boolean type mismatch", "bash script execution", "error"]
timestamp: 2026-09-12T08:03:58.049932+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260912_030030
importance: 3
confidence: 1
---
# Summary

The attempt to run a background script failed because the 'notify' parameter was passed as a string "True" instead of a boolean value. This prevented the execution of the mirror-okf.sh hook.

## Facts
- Command attempted: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error message: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match).
- Input value for notify was the string "True" instead of the boolean true.

## Concepts
- command line arguments
- boolean type mismatch
- bash script execution

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 3 · Confidence: 1_
