---
type: file_write
title: Write Python script to compare Plex vs embedded tag artists
description: Scratch script at all_tracks_tags.py
resource: agentmemory://observation/obs_mxz1p9wz_b7787dadeab9
tags: ["metadata comparison", "audio tags", "mutagen", "Plex library", "file_write"]
timestamp: 2026-12-22T18:36:42.227646+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python scratch script was created to compare Plex library artist metadata against embedded audio tags for all tracks. It loads track data from a TSV export, reads ID3/MP4 tags via mutagen, normalizes artist names, and categorizes mismatches between Plex and tag artists.

## Facts
- Script written to /home/davec/.hermes/cache/scratch/all_tracks_tags.py
- 2433 bytes written, verified OK
- Compares Plex track artist vs embedded audio tag artist across full library
- Uses mutagen library to read ID3/MP4 tags (TIT2, TPE1, TALB, TPE2 and MP4 equivalents)
- Reads input from /tmp/plex_all_tracks.tsv, writes output to /tmp/all_tracks_with_tags.json
- Classifies mismatches into same-words-different-order vs real mismatches

## Concepts
- metadata comparison
- audio tags
- mutagen
- Plex library

## Files
- `/home/davec/.hermes/cache/scratch/all_tracks_tags.py`

_Importance: 5 · Confidence: 1_
