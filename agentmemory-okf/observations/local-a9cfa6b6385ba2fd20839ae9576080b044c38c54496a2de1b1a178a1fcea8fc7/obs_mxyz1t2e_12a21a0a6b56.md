---
type: CommandRun
title: Plex library database queried for Various Artists media
description: Post-tool-call observation of terminal command extracting Plex token and running read-only SQLite queries
resource: agentmemory://observation/obs_mxyz1t2e_12a21a0a6b56
tags: ["Plex Media Server", "SQLite library database", "metadata_items table", "PlexOnlineToken extraction", "Various Artists", "commandrun"]
timestamp: 2026-12-22T17:22:28.070400+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted the PlexOnlineToken from Preferences.xml and executed read-only SQL queries against the Plex Media Server library database to enumerate Various Artists albums, tracks, and media files organized under Videos parent collections. The output revealed library IDs, track hierarchies, and media file paths. This was a read-only reconnaissance operation with no modifications to the system.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep and cut
- Ran read-only SQLite queries against /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Queried metadata_items table for metadata_type=9 albums with parent_ids 47816, 12360, 12083
- Returned VA albums including Kaos Totally Mixed (12084, 258386), Birthday Songs (12361), Sleep (47817), and Videos (2259988, 2259997)
- Listed tracks and media files under Videos parent items with file paths under /alpha/media/music/Tommy T - Videos/
- Command completed successfully with status ok, duration 2814 ms, no error message

## Concepts
- Plex Media Server
- SQLite library database
- metadata_items table
- PlexOnlineToken extraction
- Various Artists

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
