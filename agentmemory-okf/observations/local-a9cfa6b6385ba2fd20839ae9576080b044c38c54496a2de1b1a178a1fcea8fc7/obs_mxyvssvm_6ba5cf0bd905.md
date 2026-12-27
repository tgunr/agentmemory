---
type: CommandRun
title: Dry-run music library restructure script for Plex
description: Rockin Jukebox singles moved into Artist/Album layout
resource: agentmemory://observation/obs_mxyvssvm_6ba5cf0bd905
tags: ["music library restructuring", "Plex media server", "ID3 tag editing", "mutagen", "commandrun"]
timestamp: 2026-12-22T15:51:29.074371+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script was written and dry-run to reorganize Rockin Jukebox singles from a flat directory into Plex's Artist/Album folder structure, stripping the "- Single" suffix as Plex does automatically. The dry run previewed 5 of 118 files, and mutagen confirmed ID3 title/album tags and embedded artwork on sample files before any actual moves occur.

## Facts
- Created and ran /home/davec/.hermes/cache/scratch/rj_restructure.py in dry-run mode
- Source directory /alpha/media/music/Rockin Jukebox contains 118 mp3 files
- Destination layout: /alpha/media/music/Rockin' Jukebox/<Song Title>/<Song Title> - Single.mp3
- Dry-run preview showed first 5 file mappings, e.g. "01 - Storm in my heart.mp3" -> ".../Storm in my heart/Storm in my heart - Single.mp3"
- Verified MP3 ID3 tags via mutagen: TIT2 and TALB match, 1 APIC image each for samples "01 - Storm in my heart.mp3" and "94 - Maria.mp3"
- Command was auto-approved by a previously saved 'always' approval for script execution via -c flag

## Concepts
- music library restructuring
- Plex media server
- ID3 tag editing
- mutagen

## Files
- `/home/davec/.hermes/cache/scratch/rj_restructure.py`
- `/alpha/media/music/Rockin Jukebox`
- `/alpha/media/music/Rockin' Jukebox`

_Importance: 5 · Confidence: 1_
