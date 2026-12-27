---
type: CommandRun
title: Analyze token-variant artist duplicates in Plex library
description: Python script comparing singles tags against Plex track dump
resource: agentmemory://observation/obs_mxz2vmkm_f1dbf544040f
tags: ["artist deduplication", "token normalization", "Plex library analysis", "music metadata matching", "commandrun"]
timestamp: 2026-12-22T19:09:38.182024+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script normalized artist names and grouped artists by sorted token sets, revealing 50 groups of near-duplicate artist entries in the Plex library. These duplicates stem from inconsistent name ordering (Last, First vs First Last) and repeated IDs with identical names, which matters for any tag-matching or deduplication logic against the singles list.

## Facts
- Loaded singles from /tmp/singles_with_tags.json and tracks from /tmp/plex_all_tracks.tsv
- Plex library contains 1620 total distinct artist IDs
- 50 token-variant artist groups found (same tokens, different ordering/name form)
- Examples: "Beatles, The" vs "The Beatles"; "George Benson" vs "Benson, George"; "Michael Jackson" vs "Jackson, Michael"
- Multiple IDs often map to identical display names (e.g., 3x "Armstrong, Louis", 4x "Compilations")
- Output was truncated before completing all 50 groups

## Concepts
- artist deduplication
- token normalization
- Plex library analysis
- music metadata matching

## Files
- `/tmp/singles_with_tags.json`
- `/tmp/plex_all_tracks.tsv`

_Importance: 5 · Confidence: 1_
