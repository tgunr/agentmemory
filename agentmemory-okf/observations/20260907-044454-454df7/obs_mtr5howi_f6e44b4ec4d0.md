---
type: Search
title: Search API and token references in apple-all-deploy index.html
description: Content search of /tmp/apple-all-deploy/index.html for /api/ and /token
resource: agentmemory://observation/obs_mtr5howi_f6e44b4ec4d0
tags: ["API endpoint discovery", "frontend fetch", "token authentication", "batch album track fetching", "search"]
timestamp: 2026-09-07T11:21:48.106140+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 2
confidence: 1
---
# Summary

The search found seven API/token references in /tmp/apple-all-deploy/index.html, showing a frontend that uses BASE for token, search, artist, and album-track endpoints. It also includes direct calls to /api/playlists with authHeaders() and /api/add-all, indicating the client integrates both base-prefixed and direct API routes.

## Facts
- The search returned total_count 7 in /tmp/apple-all-deploy/index.html.
- Line 83: const res = await fetch(BASE + '/token');
- Line 146: const d = await apiCall(BASE + `/api/search?term=${encodeURIComponent(term)}`);
- Line 194: const d = await apiCall(BASE + `/api/artist/top-songs?id=${currentArtist.id}`);
- Line 201: const d = await apiCall(BASE + `/api/artist/albums?id=${currentArtist.id}`);
- Line 278: const part = await Promise.all(batch.map(al => apiCall(BASE + `/api/album/tracks?id=${al.id}`)));
- Line 336: const d = await apiCall('/api/playlists', authHeaders());
- Line 356: const res = await fetch('/api/add-all', {"

## Concepts
- API endpoint discovery
- frontend fetch
- token authentication
- batch album track fetching

## Files
- `/tmp/apple-all-deploy/index.html`

_Importance: 2 · Confidence: 1_
