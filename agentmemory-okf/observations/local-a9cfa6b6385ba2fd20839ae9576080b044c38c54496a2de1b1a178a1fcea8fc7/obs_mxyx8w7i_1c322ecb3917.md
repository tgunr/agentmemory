---
type: CommandRun
title: Plex metadata refresh and poster deletion returned 404s
description: Post-tool hook output from terminal command execution
resource: agentmemory://observation/obs_mxyx8w7i_1c322ecb3917
tags: ["Plex Media Server API", "shell command execution", "metadata refresh", "PlexOnlineToken", "commandrun"]
timestamp: 2026-12-22T16:31:59.502280+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A shell command removed poster images from a Rockin Jukebox music folder, then attempted to refresh three Plex library metadata items via the Plex API using an extracted token. All refresh and thumbnail requests returned 404, indicating the metadata IDs do not exist or are inaccessible, and the activities feed was empty. The command completed with exit code 0 despite the HTTP failures.

## Facts
- Tool: terminal; task_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
- Command deleted /alpha/media/music/Rockin Jukebox/poster.jpg and artist-poster.jpg
- Plex token extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Refresh calls for metadata IDs 2260090, 2260120, 2260240 all returned HTTP 404
- Thumb downloads for same IDs returned 404 with 85 bytes each
- Activities endpoint returned no titles
- Exit code 0; duration 17218ms; command was flagged for delete in root path and auto-approved

## Concepts
- Plex Media Server API
- shell command execution
- metadata refresh
- PlexOnlineToken

## Files
- `/alpha/media/music/Rockin Jukebox/poster.jpg`
- `/alpha/media/music/Rockin Jukebox/artist-poster.jpg`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_
