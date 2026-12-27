---
type: FileRead
title: Read server.js API route handlers (artists, albums, tracks, playlists)
description: Lines 133-162 of /Users/davec/apple-music-add-all/server.js
resource: agentmemory://observation/obs_mtr4y9ud_e116aeae16db
tags: ["Apple Music API", "Express route handlers", "fetchAll pagination", "fileread"]
timestamp: 2026-09-07T11:06:42.128518+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

This section of server.js defines Express-style route handlers for Apple Music catalog queries: artist search, top songs, albums, album tracks, and the start of the playlists endpoint. The handlers rely on appleFetch and fetchAll helpers and read storefront/id from query params with 'us' defaults.

## Facts
- GET /api/search/artists uses appleFetch to /v1/catalog/{storefront}/search with types=artists, limit=10
- GET /api/artist/top-songs fetches artist views=top-songs via appleFetch and returns the top-songs view or { data: [] }
- GET /api/artist/albums fetches all albums via fetchAll on /v1/catalog/{sf}/artists/{id}/albums?limit=100
- GET /api/album/tracks fetches all tracks via fetchAll on /v1/catalog/{sf}/albums/{id}/tracks?limit=100
- GET /api/playlists requires x-user-token header, returns 400 'Missing Music User Token' if absent
- File is 230 lines total; read was truncated at line 162, hint to continue at offset 163

## Concepts
- Apple Music API
- Express route handlers
- fetchAll pagination

## Files
- `/Users/davec/apple-music-add-all/server.js`

_Importance: 4 · Confidence: 1_
