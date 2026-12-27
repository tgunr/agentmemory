---
type: CommandRun
title: Analyze top-level music track tag presence
description: Grouped /tmp/all_tracks_with_tags.jsonl by path component and summarized tag fields
resource: agentmemory://observation/obs_my037luu_5b14b524e4d9
tags: ["music metadata inventory", "ID3 tag presence", "path-based grouping", "commandrun"]
timestamp: 2026-12-23T12:06:43.302865+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

The script inventoried track metadata by top-level library folder. Singles and Unknown Artist have large gaps in artist/album/title tags, while Compilations shown have complete tags. The output was truncated, so Soundtrack and Various Artists summaries are not available.

## Facts
- Read and grouped records from /tmp/all_tracks_with_tags.jsonl by the fifth path component.
- Singles contains 1039 tracks; tag presence counts are 954 with artist/album/title, 79 with artist/title, 3 with artist only, 2 with no tags, and 1 with title only.
- Shown Singles examples include artist-only tags and one unreadable file with error "can't sync to MPEG frame".
- Unknown Artist contains 1038 tracks; tag presence counts are 1020 with title only and 18 with album/title.
- Shown Unknown Artist examples have blank artist and album tags, with titles derived from filenames.
- Compilations contains 990 tracks; shown examples have artist, album, and title tags matching Plex metadata.
- Output was truncated before completing Soundtrack and Various Artists sections.

## Concepts
- music metadata inventory
- ID3 tag presence
- path-based grouping

## Files
- `/tmp/all_tracks_with_tags.jsonl`

_Importance: 4 · Confidence: 1_
