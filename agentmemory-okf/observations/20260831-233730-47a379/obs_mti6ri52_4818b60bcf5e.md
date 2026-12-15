---
type: Error
title: Terminal command failed due to invalid notify argument
description: Execution of session consolidation script
resource: agentmemory://observation/obs_mti6ri52_4818b60bcf5e
tags: ["command line arguments", "boolean type error", "session consolidation", "error"]
timestamp: 2026-09-01T04:47:29.937097+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 3
confidence: 1
---
# Summary

The attempt to run the session consolidation script failed because the terminal tool received the 'notify' argument as a string "true" instead of the boolean true. This prevented the command from executing and redirected output to log files.

## Facts
- Command: python3 ~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py --bundle ~/data/consolidated-okf/bundle --source claude
- Error: "notify must be true/false (notify on exit) or a list of strings (notify on output pattern match)."
- The input provided "true" as a string instead of a boolean value for the notify parameter.

## Concepts
- command line arguments
- boolean type error
- session consolidation

## Files
- `~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py`
- `/tmp/write_sessions_out.log`
- `/tmp/write_sessions_err.log`

_Importance: 3 · Confidence: 1_
