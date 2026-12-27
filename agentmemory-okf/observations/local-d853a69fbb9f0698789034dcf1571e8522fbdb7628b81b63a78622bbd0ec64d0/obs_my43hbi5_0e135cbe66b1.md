---
type: discovery
title: Apple Music library export inspection
description: Parsed /tmp/hermes-music/library_export.xml to understand track composition
resource: agentmemory://observation/obs_my43hbi5_0e135cbe66b1
tags: ["Apple Music library", "iTunes plist export", "matched tracks", "remote vs local tracks", "discovery"]
timestamp: 2026-12-26T07:25:21.149840+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

Inspected the iTunes/Apple Music library plist export to determine its scale and composition. The library is almost entirely cloud/remote tracks with a small number of local files, split between matched and purchased content, with a single catch-all Library playlist.

## Facts
- 42108 total tracks: 42084 Remote (cloud) and 24 File (local)
- Match status: 16112 Matched, 468 Purchased, 25528 neither
- Remote tracks are AAC audio at 256 kbps (e.g., Natasha Bedingfield)
- Only one playlist "Library" containing all 42108 items; no smart playlists
- Source file: /tmp/hermes-music/library_export.xml

## Concepts
- Apple Music library
- iTunes plist export
- matched tracks
- remote vs local tracks

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 5 · Confidence: 1_
