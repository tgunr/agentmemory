---
type: CommandRun
title: Plex metadata investigation via token, API polling, and SQLite query
description: Diagnostic command monitored Plex activities and queried library database for Rockin Jukebox tracks
resource: agentmemory://observation/obs_mxyvq8zk_75e01e405c59
tags: ["Plex Media Server", "SQLite database query", "metadata scanning", "Plex API token", "commandrun"]
timestamp: 2026-12-22T15:49:29.984488+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal script extracted a Plex authentication token, polled the Plex activities API to watch metadata updates in real time, then ran read-only SQLite queries against the Plex library database to find tracks whose file paths contain "Rockin Jukebox". The output confirmed active "Updating Metadata" scans for Three Dog Night content, indicating the server was processing media metadata during the observation window.

## Facts
- Command ran for 304066 ms (~5 minutes) with status ok and no error
- Extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Polled http://127.0.0.1:32400/activities with X-Plex-Token header every 15 seconds, up to 20 iterations
- Queried com.plexapp.plugins.library.db SQLite database for metadata_items where media_parts.file LIKE '%Rockin Jukebox%'
- Output showed "Updating Metadata" activity for Three Dog Night albums between 09:44:28 and 09:49:13

## Concepts
- Plex Media Server
- SQLite database query
- metadata scanning
- Plex API token

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
