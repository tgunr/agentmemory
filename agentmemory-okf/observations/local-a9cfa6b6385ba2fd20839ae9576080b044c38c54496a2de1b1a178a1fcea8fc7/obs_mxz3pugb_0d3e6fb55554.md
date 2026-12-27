---
type: CommandRun
title: Python analysis of track tag mismatches
description: Analyzed /tmp/all_tracks_with_tags.jsonl for artist/albumartist discrepancies
resource: agentmemory://observation/obs_mxz3pugb_0d3e6fb55554
tags: ["music library tag normalization", "artist mismatch detection", "data quality analysis", "commandrun"]
timestamp: 2026-12-22T19:33:08.075454+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Executed a Python script to diagnose tagging inconsistencies in a music library dataset. The analysis revealed that Three Dog Night is heavily over-attributed: 3,351 tracks with empty albumartist and 2,548 VA/compilation tracks are tagged as Three Dog Night, while only 30 tracks actually have TDN as the tag artist. This indicates a systematic tag matching or migration problem affecting thousands of tracks.

## Facts
- Script loaded JSONL records and normalized tag_artist vs artist for mismatch detection
- 30,560 tracks have empty tag_albumartist; top artist is Three Dog Night with 3,351 tracks
- 2,560 tracks have VA/Compilations as tag_albumartist; 2,548 of those are tagged as Three Dog Night
- 6,394 total Three Dog Night tracks exist; only 30 have tag_artist matching 'three dog night'
- 741 TDN albums spread across 741 distinct album IDs, appearing in folders under many different artists
- TDN albumartist distribution: 3,351 empty, 2,548 various artists, 59 soundtrack, 36 unknown, 30 original soundtrack

## Concepts
- music library tag normalization
- artist mismatch detection
- data quality analysis

## Files
- `/tmp/all_tracks_with_tags.jsonl`

_Importance: 5 · Confidence: 1_
