---
type: FileRead
title: Read /api/add-all endpoint handler in server.js
description: Lines 176-235 of 240 in /tmp/apple-music-fix/server.js
resource: agentmemory://observation/obs_mx90i4y7_2ad41a8cd731
tags: ["Express.js route handler", "Apple Music API integration", "playlist deduplication", "playlist creation", "fileread"]
timestamp: 2026-12-04T13:21:09.007367+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

Read a section of server.js showing the /api/add-all POST endpoint that manages Apple Music library playlists. The handler validates auth and input, fetches or creates a playlist, deduplicates against existing tracks, and batch-adds new songs via the Apple Music API. This reveals the core playlist population logic of the Music Vault Add-All feature.

## Facts
- Tool read_file read /tmp/apple-music-fix/server.js at offset 176, limit 60
- File is 240 lines, 10066 bytes, output truncated with hint to use offset=236
- Code implements POST /api/add-all route requiring x-user-token header
- Handler adds tracks to an existing playlist (playlistId) or creates a new library playlist named "{artist.name} — Full Catalog"
- Deduplication skips tracks already present in the playlist by track ID
- Tracks are batch-added via Apple Music API POST /v1/me/library/playlists/{id}/tracks with { id, type: 'songs' } payload
- Response returns { added, skipped, playlistName, playlistId }

## Concepts
- Express.js route handler
- Apple Music API integration
- playlist deduplication
- playlist creation

## Files
- `/tmp/apple-music-fix/server.js`

_Importance: 5 · Confidence: 1_
