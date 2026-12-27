---
type: file_write
title: Write Python script to analyze artist tag mismatches
description: Scratch analysis script for music library tag consistency
resource: agentmemory://observation/obs_mxz3uagy_b3d90d61ec20
tags: ["music tag analysis", "artist name normalization", "JSONL processing", "mismatch detection", "file_write"]
timestamp: 2026-12-22T19:36:35.458996+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

Wrote a Python analysis script that loads track metadata from a JSONL file, normalizes artist names using Unicode NFKD normalization and token comparison, and identifies tracks where tag_artist differs from the Plex artist field. The script separates placeholder tag artists from genuine mismatches and aggregates statistics by album, directory, and Plex artist to help diagnose tag inconsistency in a music library.

## Facts
- Wrote /home/davec/.hermes/cache/scratch/analyze_mismatch.py (2591 bytes)
- Script reads /tmp/all_tracks_with_tags.jsonl and normalizes tag_artist vs artist for mismatch detection
- Categorizes mismatches into placeholder tag artists (Various Artists, compilations, soundtrack, unknown, etc.) vs real mismatches
- Reports album-level mismatch stats, empty tag artists, and top directories containing mismatches
- Write operation verified OK with no lint errors

## Concepts
- music tag analysis
- artist name normalization
- JSONL processing
- mismatch detection

## Files
- `/home/davec/.hermes/cache/scratch/analyze_mismatch.py`

_Importance: 4 · Confidence: 1_
