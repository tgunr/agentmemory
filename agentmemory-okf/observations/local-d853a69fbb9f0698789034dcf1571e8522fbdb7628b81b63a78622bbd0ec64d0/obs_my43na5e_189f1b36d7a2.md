---
type: CommandRun
title: iTunes library export analysis
description: Counts of Matched/Purchased/Apple Music tracks and local file tracks
resource: agentmemory://observation/obs_my43na5e_189f1b36d7a2
tags: ["iTunes library XML", "Apple Music cloud matching", "DRM m4p files", "music library migration", "commandrun"]
timestamp: 2026-12-26T07:29:59.330453+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

Analyzed the iTunes library XML export to categorize tracks by cloud status. The vast majority are cloud Matched/Purchased or Apple Music subscription items; only a handful are local files, mostly DRM-protected .m4p subscription downloads. This informs migration planning: most content is re-downloadable from Apple, while local DRM'd files need special handling.

## Facts
- 42,108 total tracks in library_export.xml
- 16,112 Matched tracks, 91.9 GB total, avg 5.7 MB, mostly AAC 256 kbps (16,087 at 256)
- 468 Purchased tracks, 2.86 GB total, all 256 kbps (465 AAC + 3 MPEG-4 video)
- 5,587 Apple Music subscription AAC files (not Matched/Purchased)
- Local file tracks are few: 3 local .m4a/.mp3 plus several DRM'd .m4p Apple Music subscription files
- File track locations span /Volumes/alpha/media/itunes, /Volumes/alpha/music, and /Users/davec/Music

## Concepts
- iTunes library XML
- Apple Music cloud matching
- DRM m4p files
- music library migration

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 5 · Confidence: 1_
