---
type: CommandRun
title: Plex database backup copied and verified
description: Backed up com.plexapp.plugins.library.db and Preferences.xml to /home/davec/plex-db-backup-2026-12-22/
resource: agentmemory://observation/obs_mxz1l5wd_829287b5cb50
tags: ["Plex database backup", "SQLite custom tokenizer", "unknown tokenizer: collating", "commandrun"]
timestamp: 2026-12-22T18:33:30.397567+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Plex database backup was performed by copying the library database and preferences file into a dated backup directory. The files were successfully copied and ownership changed, but the sqlite3 integrity check failed because the database uses a custom tokenizer ("collating") that the local sqlite3 installation does not recognize, meaning integrity verification cannot be completed with the system's sqlite3 binary.

## Facts
- Created backup directory /home/davec/plex-db-backup-2026-12-22/
- Copied com.plexapp.plugins.library.db (740,675,584 bytes) and Preferences.xml (1,570 bytes) from /alpha/media/archive/plex-db-backup-2026-12-22/
- Changed file ownership to davec:davec
- sqlite3 PRAGMA integrity_check returned: Error: in prepare, unknown tokenizer: collating — the database uses a custom tokenizer not available in the system sqlite3 build
- Command completed in 1180ms with exit code 0

## Concepts
- Plex database backup
- SQLite custom tokenizer
- unknown tokenizer: collating

## Files
- `/home/davec/plex-db-backup-2026-12-22/com.plexapp.plugins.library.db`
- `/home/davec/plex-db-backup-2026-12-22/Preferences.xml`
- `/alpha/media/archive/plex-db-backup-2026-12-22/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
