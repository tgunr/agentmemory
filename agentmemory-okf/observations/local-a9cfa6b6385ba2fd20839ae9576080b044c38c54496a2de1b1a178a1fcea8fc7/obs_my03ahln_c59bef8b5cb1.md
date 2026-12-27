---
type: CommandRun
title: Analyzed music library artist tag mismatches via Python script
description: execute_code tool processed /tmp/all_tracks_with_tags.jsonl
resource: agentmemory://observation/obs_my03ahln_c59bef8b5cb1
tags: ["music metadata analysis", "artist tag normalization", "mismatch detection", "commandrun"]
timestamp: 2026-12-23T12:08:57.755750+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script was executed to diagnose artist metadata inconsistencies in a music library JSONL file. It found widespread mismatches between the library's plex artist field and normalized tag artist/albumartist fields, especially for compilations and various-artists folders, plus tracks with missing artists or titles. The results quantify the scale of the metadata cleanup problem.

## Facts
- Script loaded track records from /tmp/all_tracks_with_tags.jsonl and compared plex artist vs effective tag artist
- 6394 tracks are filed under plex artist "Three Dog Night"; only 30 have effective tag artist "Three Dog Night"
- 8640 tracks across the library have mismatched plex artist vs effective tag artist, spanning 1216 albums and 235 artists
- Top mismatch sources by plex artist: Three Dog Night (5020), Lennon John (252), Dion Celine (223), Sinatra Frank (209)
- 1530 tracks have no effective artist; 117 have no title; 20 have errors

## Concepts
- music metadata analysis
- artist tag normalization
- mismatch detection

## Files
- `/tmp/all_tracks_with_tags.jsonl`

_Importance: 5 · Confidence: 1_
