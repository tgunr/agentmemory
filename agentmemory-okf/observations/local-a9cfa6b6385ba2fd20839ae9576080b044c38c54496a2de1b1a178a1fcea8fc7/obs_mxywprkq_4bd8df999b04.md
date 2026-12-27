---
type: CommandRun
title: Failed Plex library item deletion attempts
description: DELETE requests to Plex API returned HTTP 400 for albums 2259867 and 2259876
resource: agentmemory://observation/obs_mxywprkq_4bd8df999b04
tags: ["Plex Media Server API", "Plex library deletion", "SQLite database query", "HTTP DELETE", "PlexOnlineToken authentication", "commandrun"]
timestamp: 2026-12-22T16:17:07.034693+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A shell command attempted to delete two Plex Media Server library albums via the local REST API on port 32400 using an extracted PlexOnlineToken. Both DELETE requests returned HTTP 400 errors, indicating the deletions failed. A follow-up SQLite query against the Plex library database confirmed the metadata items still exist and 118 media parts continue to reference 'Rockin Jukebox' files.

## Facts
- DELETE request for metadata item 2259867 returned HTTP 400
- DELETE request for metadata item 2259876 returned HTTP 400
- Authentication token extracted from Plex Preferences.xml via grep and cut
- SQLite query found 118 media_parts where file LIKE '%Rockin Jukebox%'
- SQLite query found 3 metadata_items with IDs (2259867, 2259876, 2259877)
- Command auto-approved despite sudo privilege escalation flag
- Command duration 7153ms, exit code 0

## Concepts
- Plex Media Server API
- Plex library deletion
- SQLite database query
- HTTP DELETE
- PlexOnlineToken authentication

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
