---
type: CommandRun
title: Explore macOS Music library directory structure
description: Inspected ~/Music/Music contents via terminal
resource: agentmemory://observation/obs_my41nmxq_3fbf4f21ca0e
tags: ["macOS Music library", "Apple Music library bundle", "iTunes migration", "commandrun"]
timestamp: 2026-12-26T06:34:16.670307+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to inspect the macOS Music app directory structure at ~/Music/Music, finding a modern Music Library.musiclibrary file and Previous Libraries folder while Media and legacy iTunes paths were empty. This indicates the system uses Apple Music's library bundle format rather than the legacy iTunes Media folder organization.

## Facts
- Command: ls -la ~/Music/Music; checked Media, Media/Music, and ~/Music/iTunes directories
- ~/Music/Music contains Music Library.musiclibrary, Previous Libraries.localized, Media.localized, and .DS_Store
- Media and Media/Music directories returned no output (empty or absent)
- ~/Music/iTunes legacy directory returned no output
- Exit code 0, duration 510ms, no errors

## Concepts
- macOS Music library
- Apple Music library bundle
- iTunes migration

## Files
- `~/Music/Music`

_Importance: 3 · Confidence: 1_
