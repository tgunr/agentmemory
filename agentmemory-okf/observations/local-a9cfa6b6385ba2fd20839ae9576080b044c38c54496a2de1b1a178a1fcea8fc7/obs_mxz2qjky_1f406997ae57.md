---
type: CommandRun
title: Analyzed Plex vs tag artist mismatches in music singles
description: Python script compared normalized artist names from /tmp/singles_with_tags.json
resource: agentmemory://observation/obs_mxz2qjky_1f406997ae57
tags: ["music metadata reconciliation", "artist name normalization", "Plex vs ID3 tag mismatch analysis", "commandrun"]
timestamp: 2026-12-22T19:05:41.026255+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script was run to identify real artist mismatches between Plex library metadata and ID3 tags in a music singles collection. Normalization (NFKD unicode, lowercase, alphanumeric-only) was applied before comparing word sets. The analysis revealed 416 true mismatches, dominated by Three Dog Night as Plex artist (312 cases), suggesting a systematic metadata issue that may require remapping or correction.

## Facts
- 416 real artist mismatches found among singles where plex artist and tag artist word sets differ after normalization
- 312 of the 416 mismatches have Three Dog Night as the Plex artist
- Other Plex artists with mismatches: Soundtrack (7), Trio Los Panchos (4), Rolling Stones The (3), Armstrong Louis (2), Hall & Oates (2), and many others with 1 each
- Common tag artists among TDN mismatch group: Kygo (5), Badfinger (4), Various Artists (4), Merle Travis (3), Aaron Neville (3), Stevie Nicks (3)
- Sample mismatch: Plex artist Afrika Bambaataa vs tag artist Whodini for song The Haunted House of Rock
- Sample mismatch: Plex artist Armstrong Louis vs tag artist Ella Fitzgerald for Cole Porter/Gershwin song book tracks
- Script executed successfully in 4815ms via execute_code tool with no errors
- Data source fields: tid, album_id, album, artist_id, artist, song, path, tag_title, tag_artist, tag_album, tag_albumartist, err

## Concepts
- music metadata reconciliation
- artist name normalization
- Plex vs ID3 tag mismatch analysis

## Files
- `/tmp/singles_with_tags.json`

_Importance: 5 · Confidence: 1_
