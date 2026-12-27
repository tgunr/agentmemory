---
type: CommandRun
title: Ran diagnostic script for album 22960
description: Plex metadata, track files, taggings, and scan logs for "#1 Hits Of Country"
resource: agentmemory://observation/obs_mxz334ya_2d15be93c185
tags: ["Plex metadata", "album track linkage", "media item count", "genre tagging", "commandrun"]
timestamp: 2026-12-22T19:15:28.594431+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The diagnostic queried the Plex database and logs for album 22960. It found 10 associated track files but a media_item_count of 0 and only Country genre tagging; no related log entries were found, which is useful for investigating album-track linkage or scan behavior.

## Facts
- Album ID 22960 is titled "#1 Hits Of Country", metadata_type 9, library_section_id 6, parent_id 1601, media_item_count 0
- Tracks 22961-22970 are associated with the album and point to files under /alpha/media/music/Compilations/#1 Hits Of Country/
- The only album tagging shown is Country with tagging ID 8790
- No log mentions were found for "#1 Hits Of Country", album ID 22960, or "Three Dog Night"
- Scan status output listed Plex Tuner Service logs and the PMS Plugin Logs directory

## Concepts
- Plex metadata
- album track linkage
- media item count
- genre tagging

## Files
- `/tmp/diag3.sh`

_Importance: 5 · Confidence: 1_
