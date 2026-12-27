---
type: CommandRun
title: Plex media database diagnostic script executed
description: bash /tmp/diag10.sh inspected media_parts, media_items, directories, and file stat for media_item_id 43141
resource: agentmemory://observation/obs_mxz3djbi_f07271e406ff
tags: ["Plex media database", "media_parts schema", "diagnostic script", "commandrun"]
timestamp: 2026-12-22T19:23:33.774369+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic script (diag10.sh) was run to inspect Plex media database tables and filesystem metadata for a specific music track. The output shows consistent data across media_parts, media_items, directories, and file stat for media_item_id 43141 (file id 39630), confirming the m4a file exists on disk with matching size and duration, owned by the plex user.

## Facts
- Command: bash /tmp/diag10.sh, exit_code 0, duration 237ms, status ok
- media_parts schema: id, media_item_id, directory_id, hash, open_subtitle_hash, file, index, size, duration, created_at, updated_at, deleted_at, extra_data
- media_parts row id=39630, media_item_id=39630, directory_id=5489, hash=9b9602880a446321c3a707951199b34b95344712, open_subtitle_hash=8969398a4c8ccab9
- File path: /alpha/media/music/Johnny Horton/Classic Country Golden 50's Vol 1/Honky-Tonk Man.m4a, size=5327607, duration=131866
- File owner: uid=997 (plex), gid=997 (plex), mode=0664
- media_items row: container=mp4, audio_codec=aac, bitrate=287914, audio_channels=2, optimized_for_streaming=1
- directories row id=5489, path=Johnny Horton/Classic Country Golden 50's Vol 1, parent_directory_id=5484
- extra_data includes ma:audioProfile=lc, ma:container=mp4, ma:deepAnalysisVersion=6, pv:deepAnalysisDate=1566349728

## Concepts
- Plex media database
- media_parts schema
- diagnostic script

## Files
- `/tmp/diag10.sh`
- `/alpha/media/music/Johnny Horton/Classic Country Golden 50's Vol 1/Honky-Tonk Man.m4a`

_Importance: 5 · Confidence: 1_
