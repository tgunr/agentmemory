---
type: FileRead
title: Session Transfer Quick Command Integration
description: references/quick-command-integration.md viewed via skill_view
resource: agentmemory://observation/obs_mtcnhbqb_5d234adf32c9
tags: ["slash commands", "quick command config", "session transfer", "SQLite verification", "fileread"]
timestamp: 2026-08-28T07:48:51.488977+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

The skill_view tool read the session-transfer quick-command integration reference markdown. It documents the slash command syntax, quick command YAML configuration using "$@" to forward positional args to a Python transfer script, and SQLite verification steps for the target profile's state.db.

## Facts
- File: references/quick-command-integration.md, skill name: session-transfer
- Slash syntax: /session-transfer <session_id_or_this> <target_profile> [project_name] [source_profile]
- Quick command config uses python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py "$@"
- Verification queries SQLite DB at ~/.hermes/profiles/<target>/state.db
- Source path: /Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md

## Concepts
- slash commands
- quick command config
- session transfer
- SQLite verification

## Files
- `references/quick-command-integration.md`
- `/Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`

_Importance: 4 · Confidence: 1_
