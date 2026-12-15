---
type: Error
title: Command execution failed due to invalid notify parameter
description: Terminal tool call with incorrect notify format
resource: agentmemory://observation/obs_mti6rtil_d32ab435fd2d
tags: ["CLI parameter validation", "JSON schema error", "session consolidation", "error"]
timestamp: 2026-09-01T04:47:44.681836+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 3
confidence: 1
---
# Summary

The agent attempted to run a session consolidation script via the terminal but encountered a schema error. The 'notify' argument was passed as a string containing a list instead of a literal JSON array, causing the tool to reject the request.

## Facts
- Command attempted: python3 ~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py --bundle ~/data/consolidated-okf/bundle --source claude
- Error message: "notify must be true/false (notify on exit) or a list of strings (notify on output pattern match)."
- The input provided ["done:"] as a JSON-encoded string rather than a native JSON list.

## Concepts
- CLI parameter validation
- JSON schema error
- session consolidation

## Files
- `~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py`

_Importance: 3 · Confidence: 1_
