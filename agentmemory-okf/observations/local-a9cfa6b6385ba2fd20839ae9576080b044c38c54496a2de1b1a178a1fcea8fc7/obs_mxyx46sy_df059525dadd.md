---
type: CommandRun
title: Plex API query for Rockin Jukebox artist
description: Local Plex Media Server library search and metadata fetch
resource: agentmemory://observation/obs_mxyx46sy_df059525dadd
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "media library browsing", "commandrun"]
timestamp: 2026-12-22T16:28:19.954617+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command authenticated to the local Plex Media Server API using a token scraped from Preferences.xml, searched for the artist "Rockin Jukebox", listed its child albums, and attempted to download the artist thumb, which returned 404. This confirms the artist exists in the library with four 2026 albums but lacks a thumb image.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Search for query "Rockin Jukebox" returned artist ratingKey="2260018", type="artist", title="Rockin' Jukebox"
- Artist children endpoint returned 4 albums: "Leave One Light On" (2260229), "Save Me the Last Dance" (2260177), "When the world falls quiet" (2260097), "One more minute" (2260157), all type="album" with year 2026 except one empty
- Artist thumb download for ratingKey 2260018 returned HTTP 404, text/html, 85 bytes; output file /tmp/rj_artist_thumb.jpg not created
- Command exit_code 0, no error; duration 588 ms

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- media library browsing

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/tmp/rj_artist_thumb.jpg`

_Importance: 5 · Confidence: 1_
