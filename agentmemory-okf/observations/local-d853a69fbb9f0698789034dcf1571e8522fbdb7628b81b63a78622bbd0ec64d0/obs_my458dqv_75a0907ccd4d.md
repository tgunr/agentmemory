---
type: CommandRun
title: Dumped Apple Music library to text file
description: Ran AppleScript to export all track metadata from Music app library
resource: agentmemory://observation/obs_my458dqv_75a0907ccd4d
tags: ["AppleScript", "Apple Music library export", "bulk metadata extraction", "commandrun"]
timestamp: 2026-12-26T08:14:23.383178+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

An AppleScript was created and executed to bulk-export metadata for all 42,109 tracks in the Apple Music library, including persistent IDs, cloud status, kind, name, artist, and album. The output (4.1 MB) was successfully written to /tmp/hermes-music/libdump.txt with no errors, enabling downstream analysis of the library.

## Facts
- AppleScript queried library playlist 1 for 42109 tracks
- Exported fields: persistent ID, cloud status, kind, name, artist, album
- Output written to /tmp/hermes-music/libdump.txt (4,088,813 bytes)
- Command completed in 1.709s with exit code 0
- Errors file was empty (no AppleScript errors)

## Concepts
- AppleScript
- Apple Music library export
- bulk metadata extraction

## Files
- `/tmp/hermes-music/dump.applescript`
- `/tmp/hermes-music/libdump.txt`
- `/tmp/hermes-music/dump.err`

_Importance: 5 · Confidence: 1_
