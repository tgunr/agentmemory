---
type: CommandRun
title: Query Apple Music library track counts by kind
description: osascript against Music app for matched/AAC/downloaded counts
resource: agentmemory://observation/obs_my42n1s3_2d7b2ab808dc
tags: ["AppleScript", "Music app", "library statistics", "commandrun"]
timestamp: 2026-12-26T07:01:48.867073+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 2
confidence: 1
---
# Summary

Ran AppleScript queries against the Music app to count library tracks by kind and playlist membership. The library contains 26,123 AAC audio files and only 1 matched AAC file; the "Downloaded Apple Music" playlist holds 5,495 tracks.

## Facts
- Tracks in library playlist 1 with cloud status matched and kind "Matched AAC audio file": 1
- Tracks in library playlist 1 with kind "AAC audio file": 26123
- Tracks in playlist "Downloaded Apple Music": 5495
- Command completed successfully with exit code 0

## Concepts
- AppleScript
- Music app
- library statistics

_Importance: 2 · Confidence: 1_
