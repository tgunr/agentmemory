---
type: CommandRun
title: Inspect exported Music library playlists
description: plistlib parsed /tmp/hermes-music/library_export.xml
resource: agentmemory://observation/obs_my43mhq8_c6ac9e0275ac
tags: ["iTunes/Music library export", "plistlib", "playlist inspection", "commandrun"]
timestamp: 2026-12-26T07:29:22.496929+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

A Python plistlib script read the exported Music library XML and listed its playlists. The export currently contains only the master "Library" playlist with 42,108 tracks, so further track-level analysis should start from that playlist.

## Facts
- The XML contains one playlist named "Library" with 42108 items.
- The playlist is marked Master=True, Visible=False, and All Items=True.
- Playlist ID is 62 and Playlist Persistent ID is 0000000000000005.
- The command completed successfully with exit code 0.

## Concepts
- iTunes/Music library export
- plistlib
- playlist inspection

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 3 · Confidence: 1_
