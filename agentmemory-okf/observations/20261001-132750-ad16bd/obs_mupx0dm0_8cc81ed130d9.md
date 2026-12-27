---
type: CommandRun
title: Hermes state.db integrity and schema version check
description: Verified develop profile database consistency and potential ID collisions with main state.db
resource: agentmemory://observation/obs_mupx0dm0_8cc81ed130d9
tags: ["SQLite database integrity check", "schema version migration", "primary key ID collision", "Hermes email client state.db", "commandrun"]
timestamp: 2026-10-01T19:16:19.556786+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Ran sqlite3 integrity checks on the Hermes develop profile database and the global state.db. The develop database is internally consistent with no orphaned messages, and both databases share schema version 31. However, message ID ranges overlap (develop: 1-3832; main has 3672 rows with id <= 3832), which would cause collisions if the databases were merged without ID remapping.

## Facts
- develop profile: 56 sessions, 3785 messages, 0 orphan messages
- schema_version is 31 in both ~/.hermes/profiles/develop/state.db and ~/.hermes/state.db
- develop messages ID range is 1 to 3832
- main state.db contains 3672 messages with id <= 3832, indicating potential ID collision on merge

## Concepts
- SQLite database integrity check
- schema version migration
- primary key ID collision
- Hermes email client state.db

## Files
- `~/.hermes/profiles/develop/state.db`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
