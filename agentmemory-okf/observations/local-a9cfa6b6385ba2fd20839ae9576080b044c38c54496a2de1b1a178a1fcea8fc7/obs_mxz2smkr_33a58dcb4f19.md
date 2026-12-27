---
type: CommandRun
title: Music tag mismatch analysis script results
description: Compared tag artist vs albumartist across library; found 416 real mismatches
resource: agentmemory://observation/obs_mxz2smkr_33a58dcb4f19
tags: ["music metadata", "tag mismatch analysis", "albumartist normalization", "library audit", "commandrun"]
timestamp: 2026-12-22T19:07:18.219577+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script analyzed music library tag consistency, comparing directory-derived artist/album names against embedded tags. It found 416 real mismatches, dominated by "Various Artists" albumartist tags (269) and empty albumartist fields (37). Output lists per-track examples showing discrepancies such as featured artists, compilation albums, and naming normalization differences (e.g., "Cars" vs "The Cars", "Chopin" vs "Frédéric Chopin").

## Facts
- 416 real mismatches identified between directory-derived artist/album and tags
- 24 mismatches where tag artist equals tag albumartist
- 269 mismatches where tag albumartist is "Various Artists"
- 37 mismatches where tag albumartist is empty
- TDN-plex rows: Various Artists 268, empty 28, B.S.O. 3, Soundtrack 2, Original Soundtrack 1, plus individual artists
- non-TDN rows: empty 9, Soundtrack 7, Trío Los Panchos 4, The Rolling Stones 3, Ella Fitzgerald 2, Hall & Oates 2, Javier Solís 2, Jay-Z 2
- Examples include artist/album directory vs tag artist/albumartist discrepancies across genres and languages

## Concepts
- music metadata
- tag mismatch analysis
- albumartist normalization
- library audit

## Files
- `/home/davec/.hermes/cache/scratch/mismatch_detail.py`

_Importance: 5 · Confidence: 1_
