---
type: discovery
title: iTunes library vs media files reconciliation analysis
description: Analyzed 922 media files against library_export.xml tracks
resource: agentmemory://observation/obs_my43no60_65fd04fef277
tags: ["iTunes library reconciliation", "compilation track handling", "media file matching", "discovery"]
timestamp: 2026-12-26T07:30:17.496770+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

A Python script compared the iTunes library XML export against the actual media files on disk. 814 of 922 files matched a library track. The 108 unmatched files are mostly compilation tracks where the filesystem path uses "Compilations"/"Music" as the artist directory instead of the real artist, causing the artist-based key lookup to fail.

## Facts
- 922 media files found under /Volumes/alpha/media/itunes/Music/Media.localized
- 814 files matched a library track by normalized artist+name key
- 108 files unmatched
- Unmatched files are primarily compilations where directory artist is "Compilations" or "Music" but library track artist is the actual performer
- Sample unmatched includes ZZ Top Six Pack and One Foot In the Blues compilation tracks

## Concepts
- iTunes library reconciliation
- compilation track handling
- media file matching

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 5 · Confidence: 1_
