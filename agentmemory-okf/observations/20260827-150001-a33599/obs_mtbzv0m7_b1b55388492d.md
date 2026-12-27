---
type: file_write
title: Session-transfer quick command documentation written
description: Hermes skill reference for /session-transfer integration
resource: agentmemory://observation/obs_mtbzv0m7_b1b55388492d
tags: ["Hermes quick commands", "session transfer", "slash commands", "YAML configuration", "sqlite3 verification", "file_write"]
timestamp: 2026-08-27T20:47:39.448979+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 3
confidence: 1
---
# Summary

A markdown reference file was created explaining how to wire the session-transfer feature into Hermes quick commands, covering preferred slash syntax, YAML exec config with $@ forwarding, script argument ordering including optional source_profile, and a Python sqlite3 verification recipe for confirming the transfer landed in the target profile's state.db.

## Facts
- Created /Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md (1846 bytes)
- Documents slash syntax: /session-transfer <session_id_or_this> <target_profile> [project_name]
- Quick-command config uses "$@" to forward all args as separate positional parameters; Hermes dispatcher expands only $1 and $@
- transfer_session.py expects optional 4th arg source_profile for non-this sessions from non-active profiles
- Includes sqlite3 verification snippet querying target profile state.db for session and message counts
- Directories were created; file verified; lint skipped for .md

## Concepts
- Hermes quick commands
- session transfer
- slash commands
- YAML configuration
- sqlite3 verification

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`

_Importance: 3 · Confidence: 1_
