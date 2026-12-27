---
type: Search
title: API endpoint search results in apple-all-deploy index.html
description: Search for relative API calls in /tmp/apple-all-deploy/index.html
resource: agentmemory://observation/obs_mtr5his1_a919bf4d2d5b
tags: ["API endpoint discovery", "JavaScript fetch", "apiCall helper", "relative /api routes", "search"]
timestamp: 2026-09-07T11:21:40.170063+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 3
confidence: 1
---
# Summary

A content search of /tmp/apple-all-deploy/index.html found six relative API request sites across search, artist top songs, artist albums, album tracks, playlists, and add-all. These results indicate the frontend uses a BASE-prefixed API path and direct fetch for /api/add-all.

## Facts
- Search pattern targeted apiCall, fetch, and relative /api URL strings.
- total_count was 6, all in /tmp/apple-all-deploy/index.html.
- Line 146 calls apiCall with BASE + `/api/search?term=${encodeURIComponent(term)}`.
- Line 194 calls apiCall with BASE + `/api/artist/top-songs?id=${currentArtist.id}`.
- Line 201 calls apiCall with BASE + `/api/artist/albums?id=${currentArtist.id}`.
- Line 278 awaits Promise.all over batch.map(al => apiCall(BASE + `/api/album/tracks?id=${al.id}`)).
- Line 336 calls apiCall('/api/playlists', authHeaders()).
- Line 356 calls fetch('/api/add-all', ...).

## Concepts
- API endpoint discovery
- JavaScript fetch
- apiCall helper
- relative /api routes

## Files
- `/tmp/apple-all-deploy/index.html`

_Importance: 3 · Confidence: 1_
