---
type: CommandRun
title: Query Apple Music library via osascript
description: macOS terminal command inspecting Music app sources, playlists, and track count
resource: agentmemory://observation/obs_my41ogfy_0bcf8e2ea44b
tags: ["AppleScript", "osascript", "Apple Music automation", "macOS inter-app communication", "commandrun"]
timestamp: 2026-12-26T06:34:54.910981+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

A terminal command used osascript to query the Apple Music application on macOS, retrieving sources, user playlist names, library track count, and media folder path. The query succeeded for sources and playlists but failed to access the media folder due to permissions (error -1723), revealing 42109 tracks in the library and numerous user playlists with some duplicate names.

## Facts
- Terminal command executed via osascript with status ok, duration 628ms, no error
- Apple Music sources returned: Library, iTunes Store
- Library playlist track count: 42109
- Over 40 user playlists listed, with duplicates visible (AI, Music Videos, Spooky Tooth appear twice)
- Media folder access denied: AppleScript error -1723 (Access not allowed)
- Task ID: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0

## Concepts
- AppleScript
- osascript
- Apple Music automation
- macOS inter-app communication

_Importance: 3 · Confidence: 1_
