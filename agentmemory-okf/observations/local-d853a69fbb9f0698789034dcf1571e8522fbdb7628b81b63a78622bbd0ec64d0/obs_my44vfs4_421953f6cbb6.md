---
type: CommandRun
title: Paired disk files with matched/purchased library tracks by duration
description: Python analysis in /tmp/hermes-music comparing disk_files.json to library_export.xml
resource: agentmemory://observation/obs_my44vfs4_421953f6cbb6
tags: ["duration matching", "title collision disambiguation", "iTunes library export", "commandrun"]
timestamp: 2026-12-26T08:04:19.492618+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

A pairing script matched 577 on-disk audio files to matched/purchased iTunes library entries using normalized artist/title with title-only fallback. Most pairs agree within ~1s, confirming the disk files correspond to library tracks, but ~18 pairs exceed 5s due to title collisions across different artists or zero-duration library metadata. These bad matches need artist-aware disambiguation before any file replacement.

## Facts
- 577 disk audio files paired with candidate matched/purchased library tracks by normalized artist+title (fallback title-only)
- Duration diff median 0.07s, p90 1.25s, max 341.45s
- 498 within 1s, 538 within 2s, 549 within 3s, 18 over 5s
- Worst matches are title collisions across artists: "Just Got Paid" matched *NSYNC instead of ZZ Top; "I Need You Tonight" matched Junior M.A.F.I.A. instead of ZZ Top
- Some library tracks have Total Time 0 (e.g., 38 Special "Like No Other Night (live)"), causing large diffs

## Concepts
- duration matching
- title collision disambiguation
- iTunes library export

## Files
- `/tmp/hermes-music/disk_files.json`
- `/tmp/hermes-music/library_export.xml`

_Importance: 5 · Confidence: 1_
