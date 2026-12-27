---
type: CommandRun
title: Analyze Apple Music library export for matched/purchased tracks and duplicates
description: Python plist analysis of /tmp/hermes-music/library_export.xml
resource: agentmemory://observation/obs_my455t0e_03c6f7a4db06
tags: ["iTunes XML library export", "matched vs purchased tracks", "duplicate detection", "music library analysis", "commandrun"]
timestamp: 2026-12-26T08:12:23.198309+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

The library export was parsed to quantify matched versus purchased tracks, total size, bitrate distribution, and exact duplicates. The results show a large matched collection with only a small purchased subset and 104 exact duplicate groups.

## Facts
- Exact duplicate rows by artist, title, and duration: 104 extra rows across 104 groups.
- Matched tracks: 16112; Purchased tracks: 468.
- Matched library size: 91.9 GB; Purchased library size: 2.9 GB.
- Bitrate distribution among matched/purchased tracks is dominated by 256 kbps with 16555 tracks, plus small counts at 192, 128, 320, 120, and 198 kbps.

## Concepts
- iTunes XML library export
- matched vs purchased tracks
- duplicate detection
- music library analysis

## Files
- `library_export.xml`

_Importance: 4 · Confidence: 1_
