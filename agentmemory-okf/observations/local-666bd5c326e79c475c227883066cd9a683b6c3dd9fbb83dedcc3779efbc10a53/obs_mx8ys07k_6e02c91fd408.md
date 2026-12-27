---
type: FileRead
title: Read PlaylistApiController.php (lines 200+)
description: Nextcloud Music app playlist controller methods
resource: agentmemory://observation/obs_mx8ys07k_6e02c91fd408
tags: ["playlist controller", "Nextcloud Music app", "REST API endpoint", "fileread"]
timestamp: 2026-12-04T12:32:50.192926+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 2
confidence: 1
---
# Summary

Inspected the middle-to-end portion of PlaylistApiController, covering playlist mutation endpoints (update, addTracks, removeTracks, reorder) and cover retrieval. These methods delegate to modifyPlaylist with operation-specific argument arrays.

## Facts
- File path: /Volumes/www/nextcloud/apps/music/lib/Controller/PlaylistApiController.php
- Read with offset 200, limit 120 (truncated output)
- getCover(int $id): returns FileResponse or 404 ErrorResponse
- update(int $id, ?name, ?comment, ?trackIds): rename, setComment, setTracks via modifyPlaylist
- addTracks(int $id, track, ?index): append or insert tracks at position
- removeTracks(int $id, index): removes tracks by comma-separated playlist indices
- reorder(int $id, ?fromIndex, ?toIndex): moves single track within playlist

## Concepts
- playlist controller
- Nextcloud Music app
- REST API endpoint

## Files
- `/Volumes/www/nextcloud/apps/music/lib/Controller/PlaylistApiController.php`

_Importance: 2 · Confidence: 1_
