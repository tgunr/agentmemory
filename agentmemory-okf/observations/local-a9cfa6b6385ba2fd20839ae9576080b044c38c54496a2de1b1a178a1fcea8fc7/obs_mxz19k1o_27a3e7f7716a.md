---
type: CommandRun
title: Music library single-album dedupe analysis
description: Python execution analyzing Plex track exports for duplicate detection
resource: agentmemory://observation/obs_mxz19k1o_27a3e7f7716a
tags: ["Python data analysis", "Music library deduplication", "Unicode NFKD normalization", "Album/song deduplication", "commandrun"]
timestamp: 2026-12-22T18:24:28.860650+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Executed Python code to analyze a Plex music library export, computing statistics on single-track albums to inform deduplication logic. The script grouped tracks by album, flagged albums with only one song, and counted how many artists have multiple single-album releases. Results show 205 artists with multiple single albums (908 songs), which is relevant for deciding whether to dedupe singles against other albums by the same artist.

## Facts
- Loaded 41,080 track rows across 4,794 distinct albums from /tmp/plex_all_tracks.tsv
- Identified 1,347 single-track albums involving 644 distinct artists
- 439 artists have exactly 1 single album; 205 artists have more than 1 single album (908 songs total)
- Analysis uses tag_artist (not Plex artist_id) to determine same-artist relationships for dedupe
- Input data also loaded from /tmp/singles_with_tags.json

## Concepts
- Python data analysis
- Music library deduplication
- Unicode NFKD normalization
- Album/song deduplication

## Files
- `/tmp/singles_with_tags.json`
- `/tmp/plex_all_tracks.tsv`
- `/home/davec/.local/lib/python3.13/site-packages`

_Importance: 5 · Confidence: 1_
