---
type: CommandRun
title: Plex API metadata and thumb retrieval
description: Queried Plex Media Server for artist, album, and thumbnail resources
resource: agentmemory://observation/obs_mxyyg2se_cf46f5c6ea86
tags: ["Plex Media Server API", "Plex token authentication", "HTTP thumbnail retrieval", "XML media metadata", "commandrun"]
timestamp: 2026-12-22T17:05:34.238190+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted a Plex authentication token from Preferences.xml and called the Plex Media Server API at http://127.0.0.1:32400/library/metadata for artist 2260255 and album 2260256. Artist and album metadata returned valid XML, but artist and track thumbnails returned HTTP 404 while the album thumbnail downloaded successfully as a 121,497-byte JPEG.

## Facts
- Plex token extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml via PlexOnlineToken
- Artist "Rockin' Jukebox" ratingKey 2260255, MusicBrainz GUID mbid://ab8f7153-96a4-407d-b1ff-10c6d370a6cb, path /alpha/media/music/Rockin Jukebox
- Album "Rockin Jukebox" ratingKey 2260256, year 2026, thumb /library/metadata/2260256/thumb/1797959074, leafCount 118
- Album thumb downloaded successfully: HTTP 200, image/jpeg, 121497 bytes to /tmp/final_album_thumb.jpg
- Artist thumb (ratingKey 2260255) returned HTTP 404 text/html 85 bytes
- Track thumb (ratingKey 2260257) returned HTTP 404 text/html 85 bytes

## Concepts
- Plex Media Server API
- Plex token authentication
- HTTP thumbnail retrieval
- XML media metadata

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/tmp/final_album_thumb.jpg`
- `/tmp/final_artist_thumb.jpg`
- `/tmp/final_track_thumb.jpg`

_Importance: 5 · Confidence: 1_
