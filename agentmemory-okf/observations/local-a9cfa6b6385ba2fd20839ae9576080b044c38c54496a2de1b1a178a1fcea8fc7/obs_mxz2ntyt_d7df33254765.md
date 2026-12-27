---
type: CommandRun
title: Analyzed Three Dog Night tracks in Plex TSV export
description: Python script executed against /tmp/plex_all_tracks.tsv via execute_code
resource: agentmemory://observation/obs_mxz2ntyt_d7df33254765
tags: ["music library analysis", "Plex TSV export", "data quality validation", "Three Dog Night", "commandrun"]
timestamp: 2026-12-22T19:03:34.517800+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script was executed to examine how many Three Dog Night albums link to actual local folders in a Plex TSV export. The analysis found 743 albums and 6394 tracks across 2458 unique folders, with 427 multi-track albums. However, sample output revealed potential data quality issues where sampled albums contained non-TDN artists, indicating possible column misalignment or corruption in the source data.

## Facts
- Filtered /tmp/plex_all_tracks.tsv for artist 'Three Dog Night': 743 albums, 6394 tracks
- 6394 unique file paths, 2458 unique folder directories for TDN tracks
- 427 multi-track TDN albums; track count distribution: (1, 316), (2, 72), (3, 46), (4, 32), (5, 31), (12, 23), (14, 22)
- Sampled albums showed mismatched artists (Jerry Reed, Soundtracks, Little Shop of Horrors) despite TDN filter, suggesting possible data alignment issues
- Command completed successfully: exit_code 0, duration 0.14s, kernel execution_count 30

## Concepts
- music library analysis
- Plex TSV export
- data quality validation
- Three Dog Night

## Files
- `/tmp/plex_all_tracks.tsv`

_Importance: 5 · Confidence: 1_
