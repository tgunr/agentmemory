---
type: CommandRun
title: Plex metadata query failed: sqlite3 missing notes column
description: Terminal command exited 1 after Plex API call succeeded
resource: agentmemory://observation/obs_mxywpejd_0b8bdfe01c27
tags: ["Plex Media Server API", "sqlite3 database schema", "Plex Online Token", "metadata_items table", "commandrun"]
timestamp: 2026-12-22T16:16:50.137006+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A diagnostic command fetched Plex library children via the API and attempted to inspect two metadata_items rows in the Plex library database. The API call returned a valid XML MediaContainer for a music library (section 6, Various Artists, Hennie Bekker), but the sqlite3 query failed because the metadata_items table has no "notes" column, causing the command to exit with code 1.

## Facts
- Command ran 1203ms within 60s timeout and exited with code 1 (is_error: true)
- Plex API curl to http://127.0.0.1:32400/library/metadata/47816/children succeeded, returning XML MediaContainer size=5 for Music library section 6 (Various Artists, artist Hennie Bekker)
- sqlite3 readonly query on com.plexapp.plugins.library.db failed: "no such column: notes"
- Query targeted metadata_items rows id 2259867 and 2259876, requesting columns including notes which does not exist
- Command used sudo to extract PlexOnlineToken from Preferences.xml and read the library database; flagged for sudo privilege escalation and auto-approved

## Concepts
- Plex Media Server API
- sqlite3 database schema
- Plex Online Token
- metadata_items table

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
