---
type: discovery
title: Available tools and Music.app export formats surveyed
description: Checked audio tooling, Python mutagen, and disk space for music library work
resource: agentmemory://observation/obs_my43f2kf_dcfa3271fb9f
tags: ["Music.app export formats", "ffmpeg audio processing", "mutagen metadata", "atomicparsley", "discovery"]
timestamp: 2026-12-26T07:23:36.255263+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Surveyed the environment for music library export and audio processing. Music.app can export playlists in multiple formats including M3U/M3U8. ffprobe and ffmpeg are available, but mutagen and atomicparsley are missing, which may limit metadata manipulation. Disk space on the target volume is ample.

## Facts
- Music.app export formats include plain text, Unicode text, XML, M3U, M3U8
- ffprobe and ffmpeg are available at /opt/homebrew/bin
- atomicparsley is not installed
- mutagen is not installed in either python3 or /usr/bin/python3
- /Volumes/alpha has 2.3Ti total, 37Mi used, 2.3Ti available

## Concepts
- Music.app export formats
- ffmpeg audio processing
- mutagen metadata
- atomicparsley

_Importance: 4 · Confidence: 1_
