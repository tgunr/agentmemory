---
type: file_write
title: Write Python ID3 tagging script for Tommy T Videos collection
description: Created /home/davec/.hermes/cache/scratch/tt_tag.py via write_file tool
resource: agentmemory://observation/obs_mxyzqhd0_03b4be97ddcb
tags: ["ID3 tagging", "mutagen", "MP3 metadata", "batch tagging", "file_write"]
timestamp: 2026-12-22T17:41:39.300100+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script was written to batch-ID3-tag Tommy T music videos as a single album. It reads a sorted manifest and cover art from /tmp, matches MP3 files by two-digit index prefix, and writes ID3v2.3 metadata including title, artist, album, upload date, track/disc numbers, genre, and embedded cover art using the mutagen library.

## Facts
- Script written to /home/davec/.hermes/cache/scratch/tt_tag.py, 1871 bytes, status ok, 2722ms duration
- Tool: write_file; verified true; dirs created
- Script batch-tags MP3s in /alpha/media/music/Tommy T - Videos as one ID3 album using mutagen.id3
- Manifest read from /tmp/tt_manifest.json; cover art from /tmp/tt_cover.jpg (asserted >10000 bytes)
- Tags set: TIT2 (title), TPE1/TPE2 (artist/album artist "Tommy T"), TALB (album "Videos"), TDRC/TYER (date/year), TRCK (NN/26), TPOS (1/1), TCON (Pop/Rock), APIC (cover JPEG)
- Date sourced from YouTube upload date (YYYYMMDD -> YYYY-MM-DD); files matched by index prefix e.g. "01 - ".mp3
- Tags saved with ID3 v2_version=3; existing matching tag frames deleted before re-adding

## Concepts
- ID3 tagging
- mutagen
- MP3 metadata
- batch tagging

## Files
- `/home/davec/.hermes/cache/scratch/tt_tag.py`

_Importance: 5 · Confidence: 1_
