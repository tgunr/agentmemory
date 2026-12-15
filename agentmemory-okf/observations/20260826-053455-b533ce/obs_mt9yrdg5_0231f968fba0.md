---
type: file_edit
title: Update session-transfer skill documentation
description: Replacing resources with technical pitfalls and usage warnings
resource: agentmemory://observation/obs_mt9yrdg5_0231f968fba0
tags: ["shell argument expansion", "positional parameters", "quick-command dispatcher", "idempotency", "file_edit"]
timestamp: 2026-08-26T10:41:17.523091+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

The documentation for the session-transfer skill was updated to replace outdated resource links with critical troubleshooting information. It highlights a specific limitation in the quick-command dispatcher regarding shell argument expansion and explains the behavior of session ID collisions.

## Facts
- Hermes quick-command dispatcher only supports `$1` and `$@` placeholders; `$2`, `$3`, etc., are passed literally.
- To forward all arguments correctly in YAML config, use `"$@"` instead of positional indices.
- `transfer_session.py` aborts if the session ID already exists in the target `state.db` to prevent message duplication.

## Concepts
- shell argument expansion
- positional parameters
- quick-command dispatcher
- idempotency

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/SKILL.md`

_Importance: 5 · Confidence: 1_
