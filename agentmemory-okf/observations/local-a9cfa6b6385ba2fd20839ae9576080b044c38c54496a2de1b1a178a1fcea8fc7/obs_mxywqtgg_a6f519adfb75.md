---
type: CommandRun
title: Plex library query for Rockin Jukebox media
description: Post-tool-call hook showing terminal command output investigating Plex metadata
resource: agentmemory://observation/obs_mxywqtgg_a6f519adfb75
tags: ["Plex Media Server", "SQLite database query", "Plex API token authentication", "metadata_items table", "commandrun"]
timestamp: 2026-12-22T16:17:56.128763+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to investigate Plex Media Server library data for "Rockin Jukebox" content. It extracted the Plex authentication token, queried the library SQLite database for matching tracks and albums, and attempted an API search. The database revealed two albums under "Various Artists" but the API search returned empty results, suggesting the content may not be indexed in the library browse view.

## Facts
- Command extracted PlexOnlineToken from Preferences.xml using grep/cut
- Queried SQLite database com.plexapp.plugins.library.db for tracks matching %Rockin Jukebox%
- Found 118 titles by artist "Various Artists" across 2 albums
- Album IDs: 2259867 "Forever in your heart" and 2259876 "Almost have it all", both parent_id 47816
- Plex API search for "Rockin Jukebox" returned no Directory results
- Command exit code was 0, auto-approved due to sudo privilege escalation flag

## Concepts
- Plex Media Server
- SQLite database query
- Plex API token authentication
- metadata_items table

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
