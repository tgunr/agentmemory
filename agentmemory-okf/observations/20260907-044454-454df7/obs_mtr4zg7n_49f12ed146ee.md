---
type: Search
title: API endpoint usage in index.html
description: Found 5 fetch/apiCall references to backend endpoints
resource: agentmemory://observation/obs_mtr4zg7n_49f12ed146ee
tags: ["API endpoints", "frontend-backend integration", "fetch API", "search"]
timestamp: 2026-09-07T11:07:37.037776+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 3
confidence: 1
---
# Summary

Searched /tmp/apple-all-deploy/index.html for API endpoint patterns and found five call sites: one direct fetch to /token and four apiCall invocations hitting /api/search, /api/artist/top-songs, /api/artist/albums, and /api/album/tracks. These represent the frontend-to-backend integration points for the Apple Music-like app.

## Facts
- Line 83: fetch('/token') for token retrieval
- Line 146: apiCall(`/api/search?term=${term}`) for search
- Line 194: apiCall(`/api/artist/top-songs?id=${id}`) for top songs
- Line 201: apiCall(`/api/artist/albums?id=${id}`) for albums
- Line 278: apiCall(`/api/album/tracks?id=${id}`) for album tracks

## Concepts
- API endpoints
- frontend-backend integration
- fetch API

## Files
- `/tmp/apple-all-deploy/index.html`

_Importance: 3 · Confidence: 1_
