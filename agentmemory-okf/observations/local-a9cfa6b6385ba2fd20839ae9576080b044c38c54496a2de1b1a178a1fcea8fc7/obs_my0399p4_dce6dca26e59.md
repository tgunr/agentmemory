---
type: CommandRun
title: Analyzed music track tags vs folder structure match
description: Python script profiled /tmp/all_tracks_with_tags.jsonl comparing tag artist to path-derived folder artist
resource: agentmemory://observation/obs_my0399p4_dce6dca26e59
tags: ["music metadata analysis", "tag vs folder matching", "data profiling", "bibliothèque musicale", "commandrun"]
timestamp: 2026-12-23T12:08:00.856305+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python analysis script loaded ~41k music track records from /tmp/all_tracks_with_tags.jsonl, normalized tag artist vs the 5th path component folder name, and reported match/mismatch counts plus top differing folders and distinct artists. This matters for understanding music library tagging quality and planning metadata cleanup or folder reorganization.

## Facts
- 41,080 total records analyzed: 36,080 folder matches tag, 3,470 folder differs, 1,530 no effective artist
- Top differing folders: Singles (1,036), Compilations (707), Arrow Records (320), French (276)
- 4,629 distinct effective artists; top: The Beatles (718), Fleetwood Mac (449), Glen Campbell (449)
- 117 files have no title tag
- No effective artist samples include paths under Unknown, Compilations, and Soundtrack folders with empty tag_artist/tag_albumartist

## Concepts
- music metadata analysis
- tag vs folder matching
- data profiling
- bibliothèque musicale

## Files
- `/tmp/all_tracks_with_tags.jsonl`

_Importance: 5 · Confidence: 1_
