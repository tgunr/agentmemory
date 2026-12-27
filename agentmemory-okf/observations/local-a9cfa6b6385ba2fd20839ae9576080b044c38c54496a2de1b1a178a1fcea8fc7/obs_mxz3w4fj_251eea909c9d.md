---
type: CommandRun
title: Analysis of 1347 single-track albums in music library
description: Python script scanned tracks, found singles distribution by directory and extension
resource: agentmemory://observation/obs_mxz3w4fj_251eea909c9d
tags: ["Music library analysis", "Single-track album detection", "File format distribution (M4A/MP3)", "Unicode string normalization", "commandrun"]
timestamp: 2026-12-22T19:38:00.943383+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A Python analysis script scanned the music track library and identified 1347 single-track albums, revealing that most singles are scattered across individual artist/album directories rather than consolidated. File formats are split between M4A (825) and MP3 (522). The script also checked the dedicated /alpha/media/music/Singles folder, informing how orphaned single tracks are currently organized before potential consolidation.

## Facts
- 1347 singles (albums with exactly one track) identified from /tmp/all_tracks_with_tags.jsonl
- File extensions: .m4a = 825, .mp3 = 522
- Most singles live one-per-directory; top multi-single dirs: Spooky Tooth (4), The Smiths soundtrack (2)
- Script used NFKD unicode normalization and regex cleaning for string comparison
- Also inspected /alpha/media/music/Singles folder contents via subprocess ls/find
- Command completed in 7056ms with status ok, no errors

## Concepts
- Music library analysis
- Single-track album detection
- File format distribution (M4A/MP3)
- Unicode string normalization

## Files
- `/tmp/all_tracks_with_tags.jsonl`
- `/alpha/media/music/Singles`

_Importance: 4 · Confidence: 1_
