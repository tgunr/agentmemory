---
type: discovery
title: Plex library single-track album data integrity query
description: Read-only SQLite inspection of Plex music library metadata for single-track album anomalies
resource: agentmemory://observation/obs_mxz0dtg4_2ee11e2cf4be
tags: ["SQLite", "Plex Media Server", "metadata_items table", "library_section_id=6 music library", "data integrity", "media_item_count discrepancy", "discovery"]
timestamp: 2026-12-22T17:59:48.052981+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite query was executed against the Plex Media Server library database to investigate data quality around single-track albums. The results reveal a significant inconsistency: 1347 single-track albums have media_item_count values that do not equal 1, while no albums correctly show media_item_count=1. Additionally, 90 blank titles and 653 distinct artists were identified, indicating metadata hygiene issues in the music library (section 6).

## Facts
- Query ran against /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- 1347 albums (metadata_type=9, library_section_id=6) have exactly 1 track child but media_item_count differs from 1
- 0 albums have media_item_count=1; 0 albums have 1 total child that is not a track
- Top single-track album artists: Three Dog Night (316), Johnny Horton (13), Bob Dylan (13), Los Panchos (11), Frank Zappa (10)
- 90 blank titles found across album/artist/track fields for single-track albums
- 653 distinct artists have single-track albums
- Command used sudo with readonly flag; auto-approved despite privilege escalation flag

## Concepts
- SQLite
- Plex Media Server
- metadata_items table
- library_section_id=6 music library
- data integrity
- media_item_count discrepancy

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
