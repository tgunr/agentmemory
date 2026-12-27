---
type: file_write
title: Write Plex library refresh test script
description: Created /tmp/test_refresh_methods.sh to diagnose Plex metadata refresh behavior
resource: agentmemory://observation/obs_mxz3bsmx_723e31706f77
tags: ["Plex Media Server metadata refresh", "Plex Media Scanner CLI", "SQLite metadata_items query", "PlexOnlineToken authentication", "file_write"]
timestamp: 2026-12-22T19:22:12.537370+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic bash script was written to /tmp/test_refresh_methods.sh to compare two Plex Media Server metadata refresh methods: the library/metadata/refresh HTTP endpoint and the Plex Media Scanner CLI. The script checks mtimes, extracts the Plex auth token, refreshes album 43140, queries the library SQLite database for track 43141 and its album/artist hierarchy, and runs a scanner refresh on the Johnny Horton music directory. This is part of troubleshooting Plex library metadata updates.

## Facts
- Wrote 1600-byte bash script to /tmp/test_refresh_methods.sh, verified and dirs created
- Script retrieves PlexOnlineToken from /var/lib/plexmediaserver/Preferences.xml
- Tests HTTP PUT refresh on library metadata item 43140 via localhost:32400
- Queries Plex SQLite DB at com.plexapp.plugins.library.db for track 43141 with parent album and artist joins
- Runs Plex Media Scanner CLI --scan --refresh --section 6 on /alpha/media/music/Johnny Horton/Classic Country Golden 50's Vol 1 as user plex
- Records file and directory mtimes of Honky-Tonk Man.m4a before and after refresh attempts
- Tool call completed in 340ms with status ok, no errors

## Concepts
- Plex Media Server metadata refresh
- Plex Media Scanner CLI
- SQLite metadata_items query
- PlexOnlineToken authentication

## Files
- `/tmp/test_refresh_methods.sh`

_Importance: 5 · Confidence: 1_
