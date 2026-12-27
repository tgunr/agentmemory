---
type: WebFetch
title: Apple Music API library-songs and playlist track removal research
description: Web search on Apple Music API endpoints for library songs (i. ids) and playlist track deletion
resource: agentmemory://observation/obs_mx9h1lcm_cf8c9590a9ed
tags: ["Apple Music API", "library songs", "playlist track removal", "MusicKit", "webfetch"]
timestamp: 2026-12-04T21:04:10.582264+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

Web search returned Apple Developer Forums and StackOverflow results covering Apple Music API library-song IDs (prefixed with "i."), DELETE endpoints for removing library songs, and payload format for removing tracks from library playlists. Useful for implementing playlist track removal and understanding library song identifier conventions.

## Facts
- Library song IDs begin with "i." prefix (e.g., i.ldDOAp0UrAa62J, i.PkdJNdAIrQozOW)
- DELETE method available on https://amp-api.music.apple.com/v1/me/library/songs/{id} for removing user resources
- Removing tracks from library playlist uses payload {'tracks': {'data': [{'id': '...', 'type': 'songs'}]}}
- Catalog playlist relationships can be curator, library, or tracks
- StackOverflow discussion exists on MusicKit API playlist update/delete/song remove (question 51038667)
- Apple Developer docs cover Get Multiple Library Songs at GET https://api.music.apple.com/v1/me/library/songs with ids query param
- Recently played tracks endpoint only reports catalog streams, not personal library playback

## Concepts
- Apple Music API
- library songs
- playlist track removal
- MusicKit

_Importance: 5 · Confidence: 1_
