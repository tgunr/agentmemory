---
type: discovery
title: iTunes library vs disk reconciliation analysis
description: 922 media files on disk cross-referenced against library_export.xml track entries
resource: agentmemory://observation/obs_my43rjmq_27f93fdee587
tags: ["iTunes library reconciliation", "media file matching", "orphaned files", "Apple Music subscription DRM", "discovery"]
timestamp: 2026-12-26T07:33:18.242512+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 6
confidence: 1
---
# Summary

A Python script walked the media directory and cross-referenced each file against the exported iTunes library plist by normalized artist and track name. The majority of on-disk files map to Purchased (326) or Matched (210) library entries, while 108 files have no library match, indicating possible orphaned files. 139 Subscription entries represent Apple Music DRM content stored locally.

## Facts
- 922 audio files found on disk under /Volumes/alpha/media/itunes/Music/Media.localized
- Files mapped to library tracks by normalized artist+title (falling back to title only)
- Match status distribution: Purchased 326, Matched 210, Subscription 139, Uploaded 122, NoLibraryMatch 108, Other/None 17
- 108 files have no matching library track entry (possible orphaned or renamed files)
- Matched tracks include both iTunes Match (Matched) and purchased (Purchased) content stored locally
- Subscription tracks (139) are Apple Music AAC files likely DRM-protected cloud content

## Concepts
- iTunes library reconciliation
- media file matching
- orphaned files
- Apple Music subscription DRM

## Files
- `/Volumes/alpha/media/itunes/Music/Media.localized`
- `/tmp/hermes-music/library_export.xml`

_Importance: 6 · Confidence: 1_
