---
type: Search
title: Search results reveal add-all playlist endpoint implementation
description: /tmp/apple-all-deploy/server.js
resource: agentmemory://observation/obs_mtr5ovxg_122b3659eb57
tags: ["Apple Music API", "playlist management", "track deduplication", "add-all endpoint", "Express route handler", "search"]
timestamp: 2026-09-07T11:27:23.761213+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

A search of server.js uncovered the add-all API endpoint implementation that lets users add an artist's full catalog to an Apple Music library playlist. The endpoint creates a playlist named "{artist} — Full Catalog" when no playlistId is given, deduplicates against existing tracks, and batch-adds songs through the Apple Music API. Results were truncated, indicating more matches exist beyond the displayed range.

## Facts
- Search pattern: add-all|playlistId|description|name: found 60 total matches (truncated)
- POST /api/add-all endpoint implemented at lines 177-226
- Endpoint requires x-user-token header and accepts artist, tracks, playlistId in body
- If no playlistId provided, creates new playlist named "{artist.name} — Full Catalog" with description "Added via Music Vault Add-All"
- Deduplication layer fetches existing playlist tracks and skips IDs already present
- Batch-adds songs via POST /v1/me/library/playlists/{playlistId}/tracks with data array of {id, type: 'songs'}
- Response includes added count, skipped count, playlistName, and playlistId

## Concepts
- Apple Music API
- playlist management
- track deduplication
- add-all endpoint
- Express route handler

## Files
- `/tmp/apple-all-deploy/server.js`

_Importance: 5 · Confidence: 1_
