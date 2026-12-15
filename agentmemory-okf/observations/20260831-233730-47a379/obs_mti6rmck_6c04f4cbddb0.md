---
type: Error
title: Terminal command failed due to invalid notify argument
description: Attempted to run session consolidation script via python3
resource: agentmemory://observation/obs_mti6rmck_6c04f4cbddb0
tags: ["CLI argument validation", "boolean type error", "session consolidation", "error"]
timestamp: 2026-09-01T04:47:35.390348+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 3
confidence: 1
---
# Summary

The attempt to run the session consolidation script failed because the 'notify' parameter was passed as a capitalized string "True" instead of a boolean value. This prevented the script from executing and redirected output/errors to /tmp/write_sessions_out.log and /tmp/write_sessions_err.log.

## Facts
- Command attempted: python3 ~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py --bundle ~/data/consolidated-okf/bundle --source claude
- Error message: "notify must be true/false (notify on exit) or a list of strings (notify on output pattern match)."
- The input provided "True" (string) instead of a boolean true/false.

## Concepts
- CLI argument validation
- boolean type error
- session consolidation

## Files
- `~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py`
- `/tmp/write_sessions_out.log`
- `/tmp/write_sessions_err.log`

_Importance: 3 · Confidence: 1_
