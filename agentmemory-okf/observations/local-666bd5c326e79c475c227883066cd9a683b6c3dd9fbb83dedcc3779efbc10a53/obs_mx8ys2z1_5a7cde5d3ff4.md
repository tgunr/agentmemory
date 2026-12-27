---
type: FileRead
title: Read PlaylistApiController.php (lines 320-388)
description: Playlist import, parse, and modify endpoints in Nextcloud music app
resource: agentmemory://observation/obs_mx8ys2z1_5a7cde5d3ff4
tags: ["Playlist API controller", "Nextcloud music app", "PHP controller", "fileread"]
timestamp: 2026-12-04T12:32:53.773519+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 3
confidence: 1
---
# Summary

Inspected the playlist controller section covering file import and parsing logic. importFromFile delegates to the file service and normalizes errors, while parseFile enriches parsed tracks with library membership and external-URL handling. The modifyPlaylist helper is only partially visible due to truncation.

## Facts
- File: /Volumes/www/nextcloud/apps/music/lib/Controller/PlaylistApiController.php
- Read with offset 320, limit 90; no error
- importFromFile(int $id, string $filePath): calls playlistFileService->importFromFile, converts playlist via toApi; handles BusinessLayerException (404 playlist), NotFoundException (404 file), UnexpectedValueException (415 unsupported media type)
- parseFile(int $fileId): calls playlistFileService->parseFile, builds file-id lookup via trackBusinessLayer->findAllFileIds; maps url entries as external with bogusUrlId and null mimetype, file entries with in_library flag
- modifyPlaylist(string $funcName) private helper declared (truncated) to invoke PlaylistBusinessLayer methods

## Concepts
- Playlist API controller
- Nextcloud music app
- PHP controller

## Files
- `/Volumes/www/nextcloud/apps/music/lib/Controller/PlaylistApiController.php`

_Importance: 3 · Confidence: 1_
