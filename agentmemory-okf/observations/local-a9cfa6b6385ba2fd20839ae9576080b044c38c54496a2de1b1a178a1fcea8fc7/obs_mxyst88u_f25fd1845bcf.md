---
type: CommandRun
title: ffprobe and atom inspection of protected M4P file
description: Inspected 01 Maria.m4p in Rockin' Jukebox / Maria - Single
resource: agentmemory://observation/obs_mxyst88u_f25fd1845bcf
tags: ["ffprobe", "M4P / FairPlay DRM", "MP4 atoms (drms, ilst, schm)", "iTunes metadata tags", "xxd", "commandrun"]
timestamp: 2026-12-22T14:27:50.142401+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Ran ffprobe and an xxd atom dump on a protected Apple Music M4P file to inspect its container format, duration, iTunes metadata tags, and DRM atoms. The file is a QuickTime/M4A container (205.66s, ~7.38MB) tagged as M4A major brand, with iTunSMPB/iTunNORM metadata and a drms atom confirming FairPlay protection. This matters for understanding how protected music files are structured and tagged in the local library.

## Facts
- Command used ffprobe -show_format -show_streams plus xxd grep for covr/ilst/mp4a/drms on /Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/Maria - Single/01 Maria.m4p
- format_name=mov,mp4,m4a,3gp,3g2,mj2; duration=205.659138s; size=7384135 bytes; bit_rate=287237; major_brand=M4A
- Tags include date=2026-06-14T12:00:00Z, account_id=davec@mac.com, copyright=℗ 2026 12421051 Records DK, sort_name=Maria, sort_album=Maria - Single, sort_artist=Rockin' Jukebox
- xxd atom dump revealed drms, mamp4a, schm, mp4a, and ilst atoms, indicating FairPlay-protected M4P with iTunes metadata
- Exit code 0, status ok, duration_ms 1433

## Concepts
- ffprobe
- M4P / FairPlay DRM
- MP4 atoms (drms, ilst, schm)
- iTunes metadata tags
- xxd

## Files
- `/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/Maria - Single/01 Maria.m4p`

_Importance: 5 · Confidence: 1_
