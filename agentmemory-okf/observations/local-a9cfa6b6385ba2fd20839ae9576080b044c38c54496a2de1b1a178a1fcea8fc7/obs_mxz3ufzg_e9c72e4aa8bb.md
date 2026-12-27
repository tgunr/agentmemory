---
type: CommandRun
title: Music library mismatch analysis completed
description: Ran analyze_mismatch.py comparing Plex library against file tags
resource: agentmemory://observation/obs_mxz3ufzg_e9c72e4aa8bb
tags: ["music library mismatch analysis", "Plex tag analysis", "audio metadata mismatch", "commandrun"]
timestamp: 2026-12-22T19:36:42.604686+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script was executed to quantify mismatches between a Plex music library and on-disk audio tags. The analysis found 6678 mismatched tracks across 2766 directories, with the Singles folder being the largest contributor. Real tag mismatches dominated (6070), often with empty or "Various Artists" albumartist tags, indicating a need for tag remediation or library re-matching.

## Facts
- Command: python3 /home/davec/.hermes/cache/scratch/analyze_mismatch.py, timeout 120s, duration 1066ms, status ok, no error
- Mismatch summary: 6678 tracks, 1035 albums, 2766 dirs, 182 distinct Plex artists
- Placeholder tag_artist mismatches: 608 (Various Artists 289, Compilations 210, Unknown 47, One Hit Wonder 35, Various 14, Unknown Artist 7, Soundtrack 5, Модест Петрович Мусоргский 1)
- Real tag_artist mismatches: 6070 (albumartist empty: 2246, albumartist VA: 2527, albumartist == tag_artist: 461, albumartist other: 836)
- Top mismatch directory: /alpha/media/music/Singles with 1036 real mismatch dirs; followed by Compilations/Now Thats 80s (190)

## Concepts
- music library mismatch analysis
- Plex tag analysis
- audio metadata mismatch

## Files
- `/home/davec/.hermes/cache/scratch/analyze_mismatch.py`

_Importance: 5 · Confidence: 1_
