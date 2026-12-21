---
type: file_edit
title: Change album tracks API endpoint format
description: Patch applied to /Users/davec/apple-music-add-all/index.html line 218
resource: agentmemory://observation/obs_mtr3ok78_a6e51fd4b28d
tags: ["API endpoint refactoring", "query parameter vs path parameter", "Promise.all", "JavaScript fetch", "file_edit"]
timestamp: 2026-09-07T10:31:09.377116+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

A patch updated the album tracks API endpoint in index.html from a path-parameter style (/api/album/{id}/tracks) to a query-parameter style (/api/album/tracks?id={id}). This change impacts how track data is prefetched for the playlist "Add All" functionality and was applied successfully without linting.

## Facts
- Old API call: /api/album/${al.id}/tracks (path parameter)
- New API call: /api/album/tracks?id=${al.id} (query parameter)
- File modified: /Users/davec/apple-music-add-all/index.html
- Patch succeeded; lint skipped (no linter for .html files)
- Change affects Promise.all prefetching of album tracks for "Add All" feature

## Concepts
- API endpoint refactoring
- query parameter vs path parameter
- Promise.all
- JavaScript fetch

## Files
- `/Users/davec/apple-music-add-all/index.html`

_Importance: 5 · Confidence: 1_
