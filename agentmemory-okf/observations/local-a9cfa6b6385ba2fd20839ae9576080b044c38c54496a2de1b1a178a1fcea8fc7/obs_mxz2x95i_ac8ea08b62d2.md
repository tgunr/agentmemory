---
type: file_write
title: Created resumable Plex tag-extraction script
description: Reads embedded audio tags for all Plex tracks, appends to JSONL
resource: agentmemory://observation/obs_mxz2x95i_ac8ea08b62d2
tags: ["mutagen audio tags", "JSONL progressive output", "resumable batch processing", "Plex music library", "file_write"]
timestamp: 2026-12-22T19:10:54.102320+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script was created to bulk-read embedded audio metadata from every Plex music track. It processes the TSV inventory, uses mutagen to extract title/artist/album/album-artist tags across ID3/Vorbis/MP4 formats, and writes results incrementally to a JSONL file so the run can be resumed after interruption.

## Facts
- Script written to /home/davec/.hermes/cache/scratch/all_tracks_tags_jsonl.py (2136 bytes, verified, lint ok)
- Reads input TSV from /tmp/plex_all_tracks.tsv (columns: tid, album_id, album, artist_id, artist, song, path)
- Output JSONL appended to /tmp/all_tracks_with_tags.jsonl in resumable mode (skips already-processed tids)
- Uses mutagen library to extract tag_title (TIT2/title/©nam), tag_artist (TPE1/artist/©ART), tag_album (TALB/album/©alb), tag_albumartist (TPE2/albumartist/aART)
- Flushes every 200 records and prints progress; supports resume by loading existing output tids

## Concepts
- mutagen audio tags
- JSONL progressive output
- resumable batch processing
- Plex music library

## Files
- `/home/davec/.hermes/cache/scratch/all_tracks_tags_jsonl.py`

_Importance: 5 · Confidence: 1_
