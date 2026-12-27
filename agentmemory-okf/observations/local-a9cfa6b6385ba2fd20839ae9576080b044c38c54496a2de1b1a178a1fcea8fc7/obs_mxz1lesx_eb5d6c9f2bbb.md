---
type: CommandRun
title: Plex library database row count and md5sum verification
description: Compared backup and live Plex Media Server metadata_items counts via sqlite3
resource: agentmemory://observation/obs_mxz1lesx_eb5d6c9f2bbb
tags: ["SQLite database", "Plex Media Server", "md5sum checksum", "commandrun"]
timestamp: 2026-12-22T18:33:41.937955+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command ran sqlite3 queries against both a Plex library database backup and the live production database. Both databases contain 257,513 metadata_items, with 41,412 items of metadata_type=10 in the backup, and the backup md5sum was recorded. The command used sudo for read-only access to the live database path and was auto-approved despite privilege escalation flags.

## Facts
- Backup database at /home/davec/plex-db-backup-2026-12-22/com.plexapp.plugins.library.db has 257513 metadata_items total and 41412 where metadata_type=10
- md5sum of backup database: 48700d0e2c30b998d728f03a0fa605b3
- Live database at /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db has 257513 metadata_items
- Command completed in 2709 ms with exit code 0 and no error
- Sudo read-only access to live database was flagged and auto-approved by smart approval

## Concepts
- SQLite database
- Plex Media Server
- md5sum checksum

## Files
- `/home/davec/plex-db-backup-2026-12-22/com.plexapp.plugins.library.db`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
