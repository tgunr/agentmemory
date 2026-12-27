---
type: CommandRun
title: Duplicate basename scan across iTunes Music folders
description: Searched Music and Apple Music directories for duplicate audio filenames
resource: agentmemory://observation/obs_my42n5qh_00ec97f8de70
tags: ["iTunes media library", "duplicate file detection", "audio file deduplication", "commandrun"]
timestamp: 2026-12-26T07:01:53.993636+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

A scan of the iTunes media library found numerous duplicate basenames across the "Music" and "Apple Music" folders, likely indicating the same tracks exist in both legacy and newer directory structures. The full-path check returned no results, so these are not identical paths—further verification (e.g., size/hash comparison) is needed to confirm true duplicates versus different encodings or versions.

## Facts
- Command scanned /Volumes/alpha/media/itunes/Music/Media.localized for *.m4a, *.mp3, *.m4p files in "Music" and "Apple Music" subfolders
- Found ~19 duplicate basenames (e.g. "01 Gimme All Your Lovin'.m4a", "02 Brown Sugar.m4a", "Lowrider.m4a") across the two directories
- Second check (full path minus extension) returned no duplicates, indicating files reside in different directories rather than identical paths
- Basenames include track-number prefixes (01-12) and song titles, suggesting possible cross-folder duplicates of the same tracks
- Exit code 0, no error

## Concepts
- iTunes media library
- duplicate file detection
- audio file deduplication

## Files
- `/Volumes/alpha/media/itunes/Music/Media.localized`

_Importance: 5 · Confidence: 1_
