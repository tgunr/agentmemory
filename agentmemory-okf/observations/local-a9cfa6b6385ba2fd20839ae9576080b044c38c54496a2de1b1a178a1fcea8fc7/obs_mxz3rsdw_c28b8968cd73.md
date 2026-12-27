---
type: CommandRun
title: Executed test_move_rescan.sh for Plex library move/rescan behavior
description: bash /tmp/test_move_rescan.sh, exit code 0, 35752ms duration
resource: agentmemory://observation/obs_mxz3rsdw_c28b8968cd73
tags: ["Plex media library rescan", "file move test", "music metadata database", "commandrun"]
timestamp: 2026-12-22T19:34:38.708771+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A bash script was run to verify that moving a music file out of a Plex library removes its database row, and moving it back restores the track along with its parent album and artist entries. The operation succeeded with exit code 0, confirming the rescan correctly handles file move-out and move-back cycles.

## Facts
- Tool: terminal, command: bash /tmp/test_move_rescan.sh, timeout 400s
- Track "Honky-Tonk Man.m4a" by Johnny Horton (artist ID 43125) was tested by moving it out and back into the library directory
- After move-out, scan returned empty result (database row removed)
- After move-back, track reappeared with parent collections: album "Johnny Horton'S Greatest Hits" (ID 43235) and compilation "Classic Country Golden 50's Vol 1" (IDs 2260403, 2260404)
- Both scans returned HTTP 200 and became idle after 15 seconds

## Concepts
- Plex media library rescan
- file move test
- music metadata database

## Files
- `/tmp/test_move_rescan.sh`

_Importance: 5 · Confidence: 1_
