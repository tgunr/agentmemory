---
type: CommandRun
title: Plex API and SQLite inspection of Tommy T artist and Videos album
description: Diagnostic query against local Plex Media Server at localhost:32400
resource: agentmemory://observation/obs_mxyzvqip_a1cef1769362
tags: ["Plex Media Server API", "Plex SQLite library database", "Plex auth token extraction", "音楽ライブラリメタデータ", "commandrun"]
timestamp: 2026-12-22T17:45:44.449587+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command extracted the Plex auth token from Preferences.xml, queried the Plex API for artist (Tommy T) and album (Videos) metadata, checked children counts, and ran SQLite queries against the Plex library database to inspect artist/album/track relationships and remaining media_parts rows for files under /Tommy T/Videos/. The output was truncated but confirmed successful API responses and database access.

## Facts
- Extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Artist "Tommy T" ratingKey 2260375 retrieved via /library/metadata/2260375 API
- Album "Videos" ratingKey 2260376, parent artist Tommy T, year 2026, retrieved via /library/metadata/2260376 API
- Music library section ID 6, UUID 9721b704-ce27-411d-9fdd-d8a9cfbbe50a
- SQLite database /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db queried for artist/album/track mappings and media_parts rows
- File path pattern searched: %/Tommy T/Videos/%
- Command completed successfully (is_error: false, status: ok, duration_ms: 2442)

## Concepts
- Plex Media Server API
- Plex SQLite library database
- Plex auth token extraction
- 音楽ライブラリメタデータ

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
