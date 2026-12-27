---
type: CommandRun
title: Analyze matched/purchased tracks in Apple Music library export
description: Inspected /tmp/hermes-music/library_export.xml for cloud and local track metadata
resource: agentmemory://observation/obs_my44denl_c439b23f24a6
tags: ["Apple Music library export", "plist parsing", "cloud vs local tracks", "matched and purchased metadata", "commandrun"]
timestamp: 2026-12-26T07:50:18.225279+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

The command parsed the Apple Music library export and found that nearly all matched/purchased tracks are cloud-only Remote tracks, with only two local File entries. This indicates the purchased/matched collection is largely not stored locally, while the full library is about 247.8 GB.

## Facts
- 16,580 tracks are marked Matched or Purchased.
- All 16,580 matched/purchased tracks have Size; total is 94.8 GB.
- Only 2 matched/purchased tracks have a Location field.
- Track Type distribution among matched/purchased tracks is Remote: 16,578 and File: 2.
- Matched/purchased tracks span 2,459 distinct albums.
- 3 matched/purchased tracks are Purchased MPEG-4 videos.
- Entire library Size total is 247.8 GB.

## Concepts
- Apple Music library export
- plist parsing
- cloud vs local tracks
- matched and purchased metadata

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 5 · Confidence: 1_
