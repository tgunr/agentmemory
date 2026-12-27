---
type: CommandRun
title: Copy Plex single-track album exports and verify contents
description: Terminal copied CSV and MD files from Hermes cache scratch to home directory
resource: agentmemory://observation/obs_mxz0ptnh_55c57b8a35d6
tags: ["Plex music library", "single-track albums", "CSV export", "Markdown report", "Plex database query", "commandrun"]
timestamp: 2026-12-22T18:09:08.189761+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command copied two Plex single-track album export files (CSV and Markdown) from the Hermes cache scratch directory to the user's home directory, then listed and previewed them. The exports contain 1347 single-track albums from Plex Music section 6, queried from com.plexapp.plugins.library.db on 2026-12-22. The operation completed successfully with exit code 0.

## Facts
- Copied plex_single_track_albums.csv (207,915 bytes) and plex_single_track_albums.md (101,177 bytes)
- Source: /home/davec/.hermes/cache/scratch/; Destination: /home/davec/
- Total: 1347 single-track albums in Plex Music section 6
- Database: com.plexapp.plugins.library.db, queried 2026-12-22
- First entry: 10,000 Maniacs - MTV Unplugged - Candy Everybody Wants
- Last entry: Yes - (blank) - Hearts (live bootleg)
- Exit code 0, no error, duration 547ms

## Concepts
- Plex music library
- single-track albums
- CSV export
- Markdown report
- Plex database query

## Files
- `/home/davec/plex-single-track-albums.csv`
- `/home/davec/plex-single-track-albums.md`
- `/home/davec/.hermes/cache/scratch/plex_single_track_albums.csv`
- `/home/davec/.hermes/cache/scratch/plex_single_track_albums.md`

_Importance: 4 · Confidence: 1_
