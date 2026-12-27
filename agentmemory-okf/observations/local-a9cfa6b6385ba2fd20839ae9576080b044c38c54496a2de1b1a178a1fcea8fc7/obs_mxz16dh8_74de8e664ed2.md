---
type: file_write
title: Write Plex single-track tag inspection script
description: Python scratch script using mutagen to read embedded tags for single-track Plex albums
resource: agentmemory://observation/obs_mxz16dh8_74de8e664ed2
tags: ["mutagen audio tag reading", "Plex library metadata mismatch detection", "single-track album identification", "ID3 and MP4 tag frames", "file_write"]
timestamp: 2026-12-22T18:22:00.380875+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python scratch script was written to detect tag mismatches in Plex single-track albums. It parses a TSV export of all tracks, isolates albums containing exactly one track, reads embedded metadata with mutagen (supporting ID3 and MP4 tag keys), and dumps results plus any errors to JSON for review.

## Facts
- Wrote /home/davec/.hermes/cache/scratch/read_single_tags.py (1876 bytes)
- Script reads /tmp/plex_all_tracks.tsv, identifies single-track albums, extracts embedded audio tags via mutagen
- Tag fields extracted: title, artist, album, albumartist (ID3 TIT2/TPE1/TALB/TPE2 and MP4 ©nam/©ART/©alb/aART)
- Results written to /tmp/singles_with_tags.json with error capture per file
- Write verified, lint status ok, no errors

## Concepts
- mutagen audio tag reading
- Plex library metadata mismatch detection
- single-track album identification
- ID3 and MP4 tag frames

## Files
- `/home/davec/.hermes/cache/scratch/read_single_tags.py`
- `/tmp/plex_all_tracks.tsv`
- `/tmp/singles_with_tags.json`

_Importance: 5 · Confidence: 1_
