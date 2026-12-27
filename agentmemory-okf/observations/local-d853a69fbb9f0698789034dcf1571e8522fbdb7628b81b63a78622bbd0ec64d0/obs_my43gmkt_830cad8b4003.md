---
type: CommandRun
title: Inspect library_export.xml track metadata distribution
description: Parsed Apple Music plist export to summarize 42,108 tracks
resource: agentmemory://observation/obs_my43gmkt_830cad8b4003
tags: ["plist parsing", "iTunes library export", "track metadata aggregation", "commandrun"]
timestamp: 2026-12-26T07:24:48.845077+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

The plist export was loaded successfully and its track population summarized by Kind, Matched, Purchased, Has Video, and Location presence. The library is dominated by AAC and MPEG audio, with most tracks having no Cloud Status and no Location field. These counts establish the baseline data shape before further filtering or transformation.

## Facts
- library_export.xml contains 42,108 tracks and 10 top-level keys including Tracks and Playlists
- Every track has Cloud Status None
- Track kinds include 15,567 Matched AAC, 10,556 AAC, 8,787 MPEG, 5,568 Apple Music AAC, 518 MPEG-4 audio, 464 Purchased AAC, 413 MPEG-4 audio, 26 Matched MPEG, 21 MPEG-4 video, 5 MPEG-4 video, 3 Purchased MPEG-4 video, 1 Matched AAC, and 156 None-kind tracks
- Most tracks lack Location; only a small handful have Location true, including some Apple Music, Purchased, MPEG, and Matched AAC tracks
- Matched is true for 15,593 tracks, Purchased is true for 468 tracks, and Has Video is true for 25 tracks

## Concepts
- plist parsing
- iTunes library export
- track metadata aggregation

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 4 · Confidence: 1_
