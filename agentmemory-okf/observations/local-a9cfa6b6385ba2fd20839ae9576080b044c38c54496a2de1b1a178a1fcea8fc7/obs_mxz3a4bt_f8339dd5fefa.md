---
type: CommandRun
title: Analyzed Three Dog Night track metadata distribution
description: Python script inspected /tmp/all_tracks_with_tags.jsonl for artist/album/tag_artist patterns
resource: agentmemory://observation/obs_mxz3a4bt_f8339dd5fefa
tags: ["music metadata analysis", "tag artist mismatch", "compilation album tagging", "commandrun"]
timestamp: 2026-12-22T19:20:54.377341+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script was executed to analyze music track metadata from /tmp/all_tracks_with_tags.jsonl, focusing on tracks by 'Three Dog Night'. It revealed that TDN tracks are heavily spread across compilation and miscellaneous albums, often with mismatched or empty tag_artist values, indicating data quality issues in the tagging pipeline.

## Facts
- 6394 tracks have artist == 'Three Dog Night'
- Top album is 'The Wonderful World Of The 60's - 100 Hit Songs' with 1039 TDN tracks; top tag artists are Santana, One Hit Wonder, empty
- Second album (ID 27527) has 1022 tracks with empty album title, mostly empty tag artists
- Many TDN tracks appear under compilation albums titled after other artists (Now Thats 80s, Monster Ballads Platinum Edition, Absolute Golden Oldies, etc.)
- Script counted TDN tracks where tag_artist == 'Three Dog Night', empty, or nonempty non-TDN
- Printed random sample of 15 TDN tracks with artist, album, song, tag_artist, and path fields
- Tool execution took 5038 ms, status ok, no error

## Concepts
- music metadata analysis
- tag artist mismatch
- compilation album tagging

## Files
- `/tmp/all_tracks_with_tags.jsonl`

_Importance: 5 · Confidence: 1_
