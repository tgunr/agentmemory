---
type: FileRead
title: Read SKILL.md for session-transfer
description: Examining documentation for session transfer tool usage
resource: agentmemory://observation/obs_mtcmswkn_411bd98f1e1c
tags: ["slash command", "shell argument expansion", "positional parameters", "database collision", "fileread"]
timestamp: 2026-08-28T07:29:52.097926+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

The user read the skill documentation for session-transfer to understand command syntax and configuration pitfalls. This reveals specific requirements for how positional arguments must be handled in the Hermes quick-command dispatcher.

## Facts
- Slash command syntax: `/session-transfer <session_id_or_this> <target_profile> [project_name] [source_profile]`
- Hermes quick-command dispatcher only expands `$1` and `$@`; `$2`, `$3`, etc., are passed literally and will break commands.
- Correct way to forward all arguments in YAML config is using `"$@"`.
- `transfer_session.py` aborts if the session ID already exists in the target `state.db` to prevent duplication.

## Concepts
- slash command
- shell argument expansion
- positional parameters
- database collision

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/SKILL.md`

_Importance: 4 · Confidence: 1_
