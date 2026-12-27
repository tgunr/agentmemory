---
type: CommandRun
title: Plex API metadata and thumbnail check for two albums
description: Queried local Plex Media Server for albums 2259988 and 2259997; thumbnails returned 404
resource: agentmemory://observation/obs_mxyzocjl_dd4ed411d8a9
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "HTTP 404 thumbnail", "commandrun"]
timestamp: 2026-12-22T17:39:59.745559+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic command extracted the Plex server token from Preferences.xml and called the Plex Metadata API for two album ratingKeys. Both albums titled "Videos" under "Various Artists" in the Music section returned valid XML metadata, but their /thumb endpoints returned 404, indicating missing thumbnail assets.

## Facts
- Terminal command ran successfully (exit_code 0, duration 930ms)
- PlexOnlineToken extracted via sudo grep from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Album 2259988 titled "Videos", parent "Various Artists", library section 6 "Music", leafCount 8, viewCount 10
- Album 2259997 titled "Videos", parent "Various Artists", library section 6 "Music", leafCount 18, viewedLeafCount 1, viewCount 1
- Thumbnail requests for both album IDs returned HTTP 404 text/html 85 bytes

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- HTTP 404 thumbnail

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_
