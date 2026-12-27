---
type: file_write
title: Write Plex diagnostic script to /tmp/diag20.sh
description: post_tool_call hook output for write_file
resource: agentmemory://observation/obs_mxz3zpyj_8ef1bfd4d3ea
tags: ["Plex Media Server", "SQLite database query", "Plex API", "Various Artists compilation diagnosis", "file_write"]
timestamp: 2026-12-22T19:40:48.811077+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic shell script was written to /tmp/diag20.sh to investigate how Plex Media Server handles Various Artists compilation albums. It reads the library database directly via sqlite3, fetches the auth token from Preferences.xml, and queries the local Plex API (port 32400) for album metadata, track listings, and tag types to determine artist-child relationships at the track level.

## Facts
- Wrote 1730-byte bash script to /tmp/diag20.sh (verified, dirs created)
- Script queries Plex Media Server SQLite DB at /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Extracts PlexOnlineToken from Preferences.xml and calls Plex API on http://127.0.0.1:32400 for Various Artists album metadata and track children
- Checks taggings for Artist tag type 18 under a Various Artists parent album

## Concepts
- Plex Media Server
- SQLite database query
- Plex API
- Various Artists compilation diagnosis

## Files
- `/tmp/diag20.sh`

_Importance: 5 · Confidence: 1_
