---
type: FileRead
title: Read index.html lines 124-183: API helpers, search, artist view
description: apple-music-add-all frontend script section
resource: agentmemory://observation/obs_mtr4tebt_277a8e86b24b
tags: ["Apple Music API client", "frontend search", "XSS escaping", "fileread"]
timestamp: 2026-09-07T11:02:54.662650+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 2
confidence: 1
---
# Summary

Read a slice of the single-page app's inline JavaScript covering HTTP helpers, search flow, and artist selection UI. It shows the client uses a backend /api/search endpoint and an Apple Music user token header, with basic XSS escaping for rendered names.

## Facts
- apiCall(url, headers) fetches JSON and throws on non-OK HTTP status
- authHeaders() returns {'x-user-token': music.musicUserToken || ''}
- doSearch() reads #search input, calls /api/search?term=..., renders artist cards into #results
- selectArtist(id) sets currentArtist and renders tabs "Top Songs" and "Singles & EPs"
- artworkUrl replaces {w}/{h} placeholders with requested size
- esc() HTML-escapes & < > " '
- fmtDur(ms) formats milliseconds as m:ss

## Concepts
- Apple Music API client
- frontend search
- XSS escaping

## Files
- `/Users/davec/apple-music-add-all/index.html`

_Importance: 2 · Confidence: 1_
