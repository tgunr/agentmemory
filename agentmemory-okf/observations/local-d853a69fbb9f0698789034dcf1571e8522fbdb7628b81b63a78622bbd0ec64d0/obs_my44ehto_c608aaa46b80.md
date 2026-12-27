---
type: discovery
title: Music library cloud status analysis via plist export
description: Inspected library_export.xml track flags and Track Type to distinguish matched/purchased/uploaded/cloud tracks
resource: agentmemory://observation/obs_my44ehto_c608aaa46b80
tags: ["iTunes library XML", "cloud status flags", "Matched vs Purchased vs Uploaded", "Track Type Remote", "Apple Music AAC", "discovery"]
timestamp: 2026-12-26T07:51:08.988947+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

Analyzed the iTunes/Music library XML export to understand how cloud status is represented. Matched and Purchased flags cover ~16.5k tracks, while the remaining ~25.5k include local uploads (AAC/MPEG audio) and cloud-streamed Apple Music tracks (Kind 'Apple Music AAC audio file', Track Type 'Remote'). Track Type 'Remote' is the key indicator of cloud-only tracks.

## Facts
- Matched flag: 16112 tracks, mostly AAC audio (15567), MPEG-4 audio (518), MPEG audio (26), Purchased AAC (1)
- Purchased flag: 468 tracks, mostly Purchased AAC audio (465), Purchased MPEG-4 video (3)
- Non-matched/non-purchased tracks: 25528, including AAC audio (10556), MPEG audio (8788), Apple Music AAC audio (5587), MPEG-4 audio (413), None (156), MPEG-4 video (26)
- Sample non-flagged track has Track Type 'Remote', indicating cloud-only (streamed) Apple Music track
- Apple Music tracks identified by Kind 'Apple Music AAC audio file' (5587 found)
- Track Type values distinguish local 'File' tracks from cloud 'Remote' tracks

## Concepts
- iTunes library XML
- cloud status flags
- Matched vs Purchased vs Uploaded
- Track Type Remote
- Apple Music AAC

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 5 · Confidence: 1_
