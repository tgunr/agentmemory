---
type: CommandRun
title: Plex library metadata inspection via SQLite and API
description: post_tool_call hook output from terminal command querying local Plex server
resource: agentmemory://observation/obs_mxyzutcw_43a6acf9720c
tags: ["Plex Media Server", "SQLite database query", "Plex API metadata", "Plex token extraction", "commandrun"]
timestamp: 2026-12-22T17:45:01.472232+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command inspected a local Plex Media Server by extracting the authentication token from Preferences.xml, querying the library SQLite database for artist/album/track metadata, and hitting the Plex REST API for artist "Tommy T" and album "Videos" details plus thumbnail images. The operation succeeded, confirming the server is reachable and the metadata structure for the target items is intact.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep and cut
- Queried SQLite DB com.plexapp.plugins.library.db read-only for metadata_items IDs 2260375 and 2260376, plus child tracks under parent_id=2260376
- Database result: ID 2260375 is artist "Tommy T" with guid plex://artist/5d07bd43403c6402905becc1
- Database result: ID 2260376 is album "Videos", parent_id 2260375, year 2026, leafCount 26
- Child track IDs under album 2260376 include 2260377 "When Angels Fall", 2260378 "You're the Dream", 2260379 "Lady Sunshine & Mr Moon", 2260380 "Christmas Dreams - My First Christmas Album"
- Plex API calls to http://127.0.0.1:32400/library/metadata/2260375 and /2260376 returned XML MediaContainer responses successfully
- Thumb download for ID 2260375 returned HTTP 200, image/jpeg, 97552 bytes
- Command completed successfully (status ok, duration 1238ms, no error)

## Concepts
- Plex Media Server
- SQLite database query
- Plex API metadata
- Plex token extraction

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
