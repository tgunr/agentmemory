---
type: CommandRun
title: Plex database backup failed with SQLite tokenizer error
description: bash /tmp/backup_plex_db.sh exited with code 1 after 191s
resource: agentmemory://observation/obs_mxz1kz2w_10c8763bc8ff
tags: ["SQLite", "tokenizer", "Plex Media Server", "database backup", "commandrun"]
timestamp: 2026-12-22T18:33:21.560486+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The Plex database backup script failed after approximately 191 seconds with a SQLite error indicating an unknown tokenizer named "collating" during statement preparation. Both the main database file and its pre-consolidation copy are approximately 740MB and owned by root, while Preferences.xml is owned by the plex user. The tokenizer error suggests a SQLite version or extension mismatch in the backup environment.

## Facts
- Executed command: bash /tmp/backup_plex_db.sh with 300 second timeout
- Command failed with exit code 1 after 191403 ms duration
- SQLite error: in prepare, unknown tokenizer: collating
- Database file com.plexapp.plugins.library.db is 740675584 bytes, owned by root
- Pre-consolidation copy com.plexapp.plugins.library.db.pre-consolidation is also 740675584 bytes
- Preferences.xml is 1570 bytes, owned by plex

## Concepts
- SQLite
- tokenizer
- Plex Media Server
- database backup

## Files
- `/tmp/backup_plex_db.sh`
- `com.plexapp.plugins.library.db`
- `com.plexapp.plugins.library.db.pre-consolidation`

_Importance: 5 · Confidence: 1_
