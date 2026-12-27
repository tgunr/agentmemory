---
type: CommandRun
title: Scanned iTunes media library for duplicate audio tracks
description: Found 918 audio files across 7.45 GB and 32 normalized-name duplicate groups
resource: agentmemory://observation/obs_my43b6bb_45a4250ba80d
tags: ["media deduplication", "iTunes library", "filesystem scan", "duplicate detection", "commandrun"]
timestamp: 2026-12-26T07:20:34.487488+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

A Python filesystem scan counted 918 audio files totaling about 7.45 GB and identified 32 duplicate groups by normalized track name. The results show both exact-size cross-library duplicates and differing-size compilation versus album copies.

## Facts
- Scanned /Volumes/alpha/media/itunes/Music/Media.localized/Music and Apple Music
- Included audio extensions .m4a, .mp3, .m4p, .aiff, .flac, and .wav
- Total files: 918; total size: 7.454847001 GB
- Grouped files by normalized basename after removing trailing parenthesized or numeric suffixes
- Found 32 duplicate groups with more than one file
- Some duplicates are identical-size .m4a and .m4p copies across Music and Apple Music
- Other duplicates differ in size between compilation and album copies

## Concepts
- media deduplication
- iTunes library
- filesystem scan
- duplicate detection

_Importance: 5 · Confidence: 1_
