---
type: CommandRun
title: Analyzed iTunes library and disk file sizes
description: Computed track categories, sizes, and duplicate counts
resource: agentmemory://observation/obs_my44xdgj_72a5083e46d6
tags: ["iTunes library analysis", "duplicate track detection", "matched and purchased tracks", "commandrun"]
timestamp: 2026-12-26T08:05:49.795374+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Ran a Python analysis over disk_files.json and library_export.xml to summarize music library composition. The library contains a large matched/purchased collection plus many uploaded and subscription tracks, with notable duplicate artist/title entries among matched/purchased tracks.

## Facts
- All disk files: 946 files, 7.93 GB
- Matched or purchased tracks: 16,580, 94.8 GB
- Uploaded tracks: 19,757
- Subscription tracks: 5,587
- File tracks: 24
- Matched/purchased duplicate keys: 859, with 998 extra copies
- Top duplicate examples include Fleetwood Mac "Go Your Own Way" (7), "Say You Love Me" (5), and "Everywhere" (5)

## Concepts
- iTunes library analysis
- duplicate track detection
- matched and purchased tracks

## Files
- `/tmp/hermes-music/disk_files.json`
- `/tmp/hermes-music/library_export.xml`

_Importance: 4 · Confidence: 1_
