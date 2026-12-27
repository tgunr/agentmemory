---
type: CommandRun
title: Plex library query for Tommy T - Videos media files
description: Read-only SQLite query and Plex API section prefs retrieval
resource: agentmemory://observation/obs_mxyznrsn_b7f432101d1a
tags: ["Plex Media Server", "SQLite database query", "Plex API library sections", "Preferences.xml token extraction", "commandrun"]
timestamp: 2026-12-22T17:39:32.855153+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A read-only investigation was performed against the Plex Media Server database to enumerate all media files in the "Tommy T - Videos" directory, returning 26 MP3 files with their metadata item IDs. The Plex authentication token was extracted from Preferences.xml and used to query library section 6 preferences via the Plex API, revealing that sonic analysis and local metadata preference are both enabled. This appears to be reconnaissance/information gathering about the Plex library configuration.

## Facts
- Queried com.plexapp.plugins.library.db via sqlite3 -readonly for media files matching "%Tommy T - Videos%"
- Found 26 MP3 files under /alpha/media/music/Tommy T - Videos/ with metadata_item_ids ranging from 2259989 to 2260015
- Extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Called Plex API http://127.0.0.1:32400/library/sections/6/prefs with X-Plex-Token
- Library section 6 prefs: musicAnalysis=true, respectTags=true, genres=1
- Command completed successfully with status ok, duration 1764ms, no errors

## Concepts
- Plex Media Server
- SQLite database query
- Plex API library sections
- Preferences.xml token extraction

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_
