---
type: CommandRun
title: Query iTunes library XML for specific tracks
description: Inspecting track metadata fields in library_export.xml
resource: agentmemory://observation/obs_my44fj94_42119a3ce3dc
tags: ["iTunes library XML", "plist parsing", "Remote vs File track type", "Matched flag", "commandrun"]
timestamp: 2026-12-26T07:51:57.496020+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

The command parsed the iTunes library XML and printed metadata for several tracks to understand the schema. Remote tracks lack a Location and may carry a Matched flag, while purchased/local tracks have File type with a filesystem path. This clarifies how to distinguish locally available vs. cloud-matched tracks.

## Facts
- Inspected /tmp/hermes-music/library_export.xml using plistlib
- Queried 5 artist/track pairs: 2 Unlimited Get Ready, 4 Non Blondes Calling All The People, ZZ Top Hi Fi Mama, a-ha Take On Me, 5th Dimension Stoned Soul Picnic
- Track fields include Artist, Name, Album, Kind, Matched, Purchased, Track Type, Size, Location
- Track Type values observed: Remote and File
- Kind values include MPEG-4 audio/video, AAC audio, Apple Music AAC audio, Purchased AAC audio
- Only A-HA Take On Me (Purchased AAC) had a local Location path under /Volumes/alpha/media/itunes/Music/...; all others have loc=- (Remote)
- Matched flag True appears on some remote tracks (e.g., 4 Non Blondes, 5th Dimension, 2 Unlimited vocal version)

## Concepts
- iTunes library XML
- plist parsing
- Remote vs File track type
- Matched flag

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 4 · Confidence: 1_
