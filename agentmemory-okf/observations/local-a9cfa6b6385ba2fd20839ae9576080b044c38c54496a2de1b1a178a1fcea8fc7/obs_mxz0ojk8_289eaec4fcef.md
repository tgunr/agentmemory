---
type: file_write
title: Wrote Plex database count script to /tmp/count_singles.sh
description: Script queries Plex SQLite DB for section 6 album/track statistics
resource: agentmemory://observation/obs_mxz0ojk8_289eaec4fcef
tags: ["Plex Media Server database", "SQLite", "shell scripting", "file_write"]
timestamp: 2026-12-22T18:08:08.456390+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A diagnostic shell script was written to count total albums, albums with exactly one track, albums with zero tracks, and total tracks in Plex library section 6 using SQLite against the Plex Media Server library database. It also validates against a CSV scratch file containing single-track album data. This is likely part of a library analysis or cleanup workflow.

## Facts
- Wrote 1070 bytes to /tmp/count_singles.sh; directories created, verified true, no lint for .sh files
- Script targets Plex DB at /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Queries count albums (metadata_type=9) and tracks (metadata_type=10) in library_section_id=6
- Also counts lines and unique values from /home/davec/.hermes/cache/scratch/plex_single_track_albums.csv
- Write operation succeeded with no errors

## Concepts
- Plex Media Server database
- SQLite
- shell scripting

## Files
- `/tmp/count_singles.sh`

_Importance: 4 · Confidence: 1_
