---
type: CommandRun
title: Analyzed Singles directory track metadata mismatch
description: Python script inspected /tmp/all_tracks_with_tags.jsonl for tracks under /alpha/media/music/Singles/
resource: agentmemory://observation/obs_mxz3wo0l_a2c4e20af380
tags: ["Plex media metadata mismatch", "music library data quality", "single track album consolidation", "commandrun"]
timestamp: 2026-12-22T19:38:26.325724+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script analyzed track records from a JSONL file and discovered a severe metadata mismatch: 1039 singles tracks from various artists are all incorrectly consolidated into one Plex album ("The Wonderful World Of The 60's - 100 Hit Songs") under artist "Three Dog Night". The tag_artist and path fields preserve the correct original artist information, indicating the Plex matching process overwrote individual single metadata with compilation album data.

## Facts
- 1039 tracks found in Singles directory, but only 1 unique album_id
- All tracks incorrectly mapped to Plex artist "Three Dog Night" and album "The Wonderful World Of The 60's - 100 Hit Songs"
- Tag fields reveal actual diverse artists: Sugarbabes, Melanie C, Fiction Factory, The Crests, Richard Strauss, etc.
- Many tracks have empty song titles and empty tag fields in Plex metadata
- Album-per-track distribution shows all 1039 tracks collapsed into a single album entry

## Concepts
- Plex media metadata mismatch
- music library data quality
- single track album consolidation

## Files
- `/tmp/all_tracks_with_tags.jsonl`

_Importance: 5 · Confidence: 1_
