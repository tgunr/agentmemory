---
type: CommandRun
title: Listed Hermes session and state database files
description: Explored ~/.hermes directory structure via terminal
resource: agentmemory://observation/obs_muxu7zr8_f37c30e35ecf
tags: ["Hermes state management", "SQLite state database", "session persistence", "request dump logging", "commandrun"]
timestamp: 2026-10-07T08:20:25.411117+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 4
confidence: 1
---
# Summary

A terminal command was run to inspect the Hermes state directory, revealing session request dumps, multiple SQLite state databases, and state JSON files. The primary state.db is nearly 1 GB with WAL/SHM sidecars and several dated backups, indicating an active, growing local state store. No files were modified; this was read-only discovery of the Hermes persistence layout.

## Facts
- Command listed ~/.hermes/sessions and ~/.hermes state DBs; exit code 0
- ~/.hermes/sessions contains request_dump JSON files from 2026-10-06 to 2026-10-07, largest ~456 KB
- State JSON files present: email-triage-state.json, gateway_state.json, mail-triage-state.json
- state.db is 979,582,976 bytes (~979 MB), modified Oct 7 03:19
- state.db.1.db is 218,345,472 bytes (~218 MB), from Jul 22
- shared-state.db is 155,648 bytes with restrictive permissions (-rw-------)
- Additional DBs: kanban.db, projects.db (empty sessions.db), verification_evidence.db
- Multiple state.db WAL/SHM files and dated backups (state.db.bak.*) exist

## Concepts
- Hermes state management
- SQLite state database
- session persistence
- request dump logging

## Files
- `~/.hermes/sessions`
- `~/.hermes/state.db`
- `~/.hermes/shared-state.db`
- `~/.hermes/sessions.db`
- `~/.hermes/kanban.db`
- `~/.hermes/projects.db`
- `~/.hermes/verification_evidence.db`
- `~/.hermes/email-triage-state.json`
- `~/.hermes/gateway_state.json`
- `~/.hermes/mail-triage-state.json`

_Importance: 4 · Confidence: 1_
