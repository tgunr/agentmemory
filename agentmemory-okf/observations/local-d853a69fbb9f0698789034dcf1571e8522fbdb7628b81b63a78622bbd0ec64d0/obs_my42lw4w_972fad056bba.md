---
type: discovery
title: iTunes Music Library XML analysis: 39449 tracks, mostly cloud-only
description: Parsed iTunes Music Library.xml in /Volumes/alpha/media/itunes
resource: agentmemory://observation/obs_my42lw4w_972fad056bba
tags: ["iTunes library XML", "plist parsing", "media collection analysis", "discovery"]
timestamp: 2026-12-26T07:00:54.896676+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Analyzed the iTunes Music Library XML to understand the collection's composition. Nearly all 39449 tracks lack local Location entries (cloud-only/Matched/Apple Music), and only 71 tracks point to local files under /Users/davec/Music/iTunes/iTunes Media. Cloud Status is None across the board, indicating no cloud sync state was recorded.

## Facts
- 39449 total tracks in library
- All tracks have Cloud Status = None (no cloud metadata present)
- Track kinds: 22478 AAC audio, 8658 MPEG audio, 6733 Apple Music AAC, 932 MPEG-4 audio, 464 Purchased AAC, 135 Purchased MPEG-4 video, 45 MPEG-4 video, 3 Matched AAC, 1 AIFF
- Only 71 tracks have a Location field; all are file:///Users/davec/Music/iTunes/iTunes Media/... local paths
- Example located tracks: Fleetwood Mac (Say You Will, Tango In The Night, Time Space), Ana Caram (Maracana)

## Concepts
- iTunes library XML
- plist parsing
- media collection analysis

## Files
- `/Volumes/alpha/media/itunes/iTunes Music Library.xml`

_Importance: 4 · Confidence: 1_
