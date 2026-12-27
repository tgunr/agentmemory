---
type: subagent
title: Hermes Session Recovery skill
description: Diagnose and recover missing Hermes sessions across Desktop, CLI, gateway, and multi-profile setups.
resource: agentmemory://observation/obs_mun3xfsf_747a2d9febe7
tags: ["Hermes session recovery", "SQLite state.db troubleshooting", "multi-profile session diagnosis", "hermes CLI session resume", "subagent"]
timestamp: 2026-09-29T20:06:41.197717+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

The hermes-session-recovery skill was viewed, providing a class-level troubleshooting procedure for missing Hermes sessions across Desktop, CLI, gateway, and multi-profile setups. It explains that session data is typically still present in SQLite state.db files but not surfaced by the Desktop UI, and outlines an audit-compare-resume recovery path using direct CLI SQLite access.

## Facts
- Skill name: hermes-session-recovery
- Tags: hermes, sessions, troubleshooting, desktop, gateway, profiles
- Canonical DB paths: ~/.hermes/state.db and ~/.hermes/profiles/<name>/state.db
- Backup locations: ~/.hermes/state.db.bak.* and state.db.pre-cnc-migration.bak
- CLI commands: hermes sessions list, hermes sessions browse, hermes --resume <session_id>, hermes --profile <name> sessions list
- Assumption: SQLite data is usually not actually gone; Desktop UI may fail to surface older sessions after WebSocket/gateway reconnect
- Diagnostic script uses Python sqlite3 to count sessions and find latest timestamp across all state.db files

## Concepts
- Hermes session recovery
- SQLite state.db troubleshooting
- multi-profile session diagnosis
- hermes CLI session resume

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 5 · Confidence: 1_
