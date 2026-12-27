---
type: CommandRun
title: Displayed Plex database backup script contents
description: Ran `cat /tmp/backup_plex_db.sh` to inspect backup procedure
resource: agentmemory://observation/obs_my038j65_fbff09a65dcb
tags: ["SQLite database backup", "Plex Media Server", "bash backup script", "commandrun"]
timestamp: 2026-12-23T12:07:26.477425+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Read the contents of a backup shell script for the Plex Media Server SQLite database. The script backs up the library database and Preferences.xml to a dated archive directory, then verifies integrity and row count. This is operational infrastructure documentation, not a system change.

## Facts
- Command: cat /tmp/backup_plex_db.sh, exit code 0, no error
- Plex DB path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Backup destination: /alpha/media/archive/plex-db-backup-2026-12-22
- Script performs sqlite3 .backup of library DB, a pre-consolidation copy, copies Preferences.xml, lists output dir, and runs PRAGMA integrity_check plus metadata_items count

## Concepts
- SQLite database backup
- Plex Media Server
- bash backup script

## Files
- `/tmp/backup_plex_db.sh`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/alpha/media/archive/plex-db-backup-2026-12-22`

_Importance: 5 · Confidence: 1_
