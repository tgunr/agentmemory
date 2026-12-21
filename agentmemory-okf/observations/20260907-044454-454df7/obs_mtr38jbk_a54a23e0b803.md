---
type: file_edit
title: Pass authHeaders() to /api/playlists fetch
description: Playlist selector now sends auth headers when loading playlists
resource: agentmemory://observation/obs_mtr38jbk_a54a23e0b803
tags: ["auth headers", "API call authentication", "playlist loading", "file_edit"]
timestamp: 2026-09-07T10:18:41.726615+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

The playlist-loading call in index.html was updated to include authHeaders(), matching the authenticated API pattern used elsewhere. This ensures the /api/playlists request carries credentials/tokens required by the backend.

## Facts
- File: /Users/davec/apple-music-add-all/index.html
- Changed `const d = await apiCall('/api/playlists');` to `const d = await apiCall('/api/playlists', authHeaders());`
- Call occurs inside a try block that populates a playlist <select> element after the "— New playlist… —" default option
- Lint skipped: no linter for .html files

## Concepts
- auth headers
- API call authentication
- playlist loading

## Files
- `/Users/davec/apple-music-add-all/index.html`

_Importance: 4 · Confidence: 1_
