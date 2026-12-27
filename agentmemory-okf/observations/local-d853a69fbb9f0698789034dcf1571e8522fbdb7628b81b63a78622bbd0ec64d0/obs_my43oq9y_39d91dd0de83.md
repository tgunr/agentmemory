---
type: CommandRun
title: Inspect m4a metadata/bitrate in iTunes library
description: ffprobe probe on up to 5 m4a files under Music/Media.localized
resource: agentmemory://observation/obs_my43oq9y_39d91dd0de83
tags: ["ffprobe", "audio metadata", "m4a", "iTunes library", "commandrun"]
timestamp: 2026-12-26T07:31:06.886055+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 2
confidence: 1
---
# Summary

Ran an ffprobe-based probe to read title/artist/album/bitrate metadata from up to five m4a files in the iTunes music library. The command completed successfully but produced no output, so no metadata/bitrate details were captured.

## Facts
- Command ran ffprobe with format_tags title,artist,album,bit_rate on up to 5 m4a files matching Music/*/*.m4a
- Working directory: /Volumes/alpha/media/itunes/Music/Media.localized
- Tool output was empty and exit code was 0

## Concepts
- ffprobe
- audio metadata
- m4a
- iTunes library

_Importance: 2 · Confidence: 1_
