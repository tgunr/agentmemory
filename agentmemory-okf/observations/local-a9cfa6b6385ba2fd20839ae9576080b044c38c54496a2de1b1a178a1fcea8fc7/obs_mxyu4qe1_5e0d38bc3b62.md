---
type: file_write
title: Python MP3 tagging script written for Rockin Jukebox
description: write_file created /home/davec/.hermes/cache/scratch/rj_tag.py (3162 bytes)
resource: agentmemory://observation/obs_mxyu4qe1_5e0d38bc3b62
tags: ["ID3 tagging", "mutagen", "MP3 metadata", "cover art embedding", "atomic file write", "file_write"]
timestamp: 2026-12-22T15:04:46.489060+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python tagging script was written to apply ID3 metadata and cover art to 118 Rockin Jukebox MP3s so Plex displays correct artist, title, and artwork. It reads a manifest and date file, backs up originals first, then rewrites each file atomically using mutagen.

## Facts
- Tool: write_file at /home/davec/.hermes/cache/scratch/rj_tag.py; status ok, 3162 bytes written, verified
- Script tags 118 MP3s in /alpha/media/music/Rockin Jukebox using /tmp/rj_manifest.json and /tmp/rj_dates.txt
- ID3 fields set: title, artist/album artist "Rockin' Jukebox", album=title, date (YYYY-MM-DD from YouTube upload), track 1/1, disc 1/1, genre Rock
- Cover art embedded from /tmp/rj_covers/NNN.jpg (1000x1000 JPEG) via APIC frame
- Originals backed up to /alpha/media/archive/Rockin Jukebox (untagged backup 2026-12-22) before modification
- Atomic writes via tempfile + os.replace; supports --dry run; uses mutagen (TIT2, TPE1, TPE2, TALB, TDRC, TRCK, TPOS, TCON, APIC)

## Concepts
- ID3 tagging
- mutagen
- MP3 metadata
- cover art embedding
- atomic file write

## Files
- `/home/davec/.hermes/cache/scratch/rj_tag.py`

_Importance: 5 · Confidence: 1_
