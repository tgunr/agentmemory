---
type: CommandRun
title: Session transfer command argument forwarding updated
description: Hermes profile config changed from positional params to "$@"
resource: agentmemory://observation/obs_mt9ypct8_a7a7eb43d4b8
tags: ["shell argument forwarding", "Hermes profile config", "session transfer", "commandrun"]
timestamp: 2026-08-26T10:39:43.386068+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

A patch command updated the Hermes default profile configuration to change how arguments are passed to the session-transfer script, replacing explicit positional parameters ($1 $2 $3) with "$@" to forward all arguments. The edit applied cleanly with lint passing, though a warning indicates the file was previously read only partially.

## Facts
- Replaced `$1 $2 $3` with `"$@"` in the session-transfer command in config.yaml
- File modified: /Users/davec/.hermes/profiles/default/config.yaml
- Patch applied successfully; lint status ok
- Warning: file was previously read with offset/limit pagination (partial view)

## Concepts
- shell argument forwarding
- Hermes profile config
- session transfer

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
