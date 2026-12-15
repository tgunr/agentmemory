---
type: file_edit
title: Update Session Transfer Documentation
description: Simplifying the transfer workflow instructions in SKILL.md
resource: agentmemory://observation/obs_mtcmp2gl_e514e91e31fc
tags: ["session transfer", "database migration", "schema mapping", "automated workflow", "file_edit"]
timestamp: 2026-08-28T07:26:53.105383+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

The documentation for the session transfer skill was updated to direct users toward the specialized `transfer_session.py` script instead of manual SQLite manipulation. This reduces error potential by leveraging the script's built-in schema mapping and collision detection.

## Facts
- Replaced complex, manual SQL-based transfer steps with instructions to use the bundled `transfer_session.py` script.
- The new workflow supports `this` keyword for the active session and auto-detection of source profiles.
- The script handles schema-aware mapping, message-ID collision detection, FTS rebuild, and verification.
- Transfer script location: `~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`

## Concepts
- session transfer
- database migration
- schema mapping
- automated workflow

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/SKILL.md`

_Importance: 5 · Confidence: 1_
