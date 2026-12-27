---
type: CommandRun
title: Plex album metadata query and thumb verification
description: Read-only SQLite inspection of Plex library database plus HTTP thumb checks
resource: agentmemory://observation/obs_mxyx4xcr_2dee5673c927
tags: ["Plex Media Server", "SQLite database query", "metadata_items table", "album thumb verification", "commandrun"]
timestamp: 2026-12-22T16:28:54.363138+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only investigation of the Plex Media Server library database confirmed that all 118 albums under parent_id 2260018 have album thumbs, and all associated tracks also have thumbs. However, direct HTTP requests to the Plex thumb endpoint showed mixed results: one thumb downloaded successfully (388KB) while three others returned 404, suggesting some referenced thumbnails may not actually be served by the server.

## Facts
- Queried Plex database at /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db with sqlite3 -readonly
- 118 distinct album thumbs found; all 118 metadata_items rows of type 9 under parent_id 2260018 have user_thumb_url set
- Sample albums include A beautiful sin (2260221), A life of love (2260089), A light in my heart (2260239), all year 2026
- All 118 tracks (metadata_type=10) under those albums have user_thumb_url populated
- Extracted PlexOnlineToken from Preferences.xml and tested thumb URLs via curl
- Thumb for id 2260229 returned HTTP 200 with 388349 bytes; ids 2260090, 2260120, 2260240 returned HTTP 404
- Command was auto-approved despite sudo privilege escalation flag

## Concepts
- Plex Media Server
- SQLite database query
- metadata_items table
- album thumb verification

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/tmp/chk_2260229.jpg`
- `/tmp/chk_2260090.jpg`
- `/tmp/chk_2260120.jpg`
- `/tmp/chk_2260240.jpg`

_Importance: 5 · Confidence: 1_
