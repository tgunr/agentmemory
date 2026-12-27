---
type: CommandRun
title: Music track deduplication analysis via Python
description: execute_code processed rows to deduplicate songs across albums and summarize artists
resource: agentmemory://observation/obs_mxz14bb2_b6a5cc28c1e1
tags: ["data deduplication", "music metadata analysis", "song title normalization", "commandrun"]
timestamp: 2026-12-22T18:20:24.254981+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script was executed to deduplicate music tracks by comparing single-track albums against multi-track albums using normalized song titles and artist IDs. The analysis identified 1140 remaining tracks after dedupe, with 170 artists having multiple single songs (713 total) and 427 artists having exactly one. This matters for understanding duplicate song distribution across an artist's discography.

## Facts
- Tool: execute_code, duration_ms: 4497, status: ok, no error
- Task ID: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
- Code normalizes song titles (NFKD, lowercase, strip non-alphanumeric) and groups tracks by album_id
- Single-track albums compared against multi-track album index by (artist_id, normalized song) to find duplicates
- Results: 170 artists with >1 remaining single song (713 songs), 427 artists with exactly 1 remaining single song, 1140 total remaining
- Top artists by remaining single-song count: Three Dog Night 252, Johnny Horton 12, Bob Dylan 10, Los Panchos 9, Frank Zappa 9

## Concepts
- data deduplication
- music metadata analysis
- song title normalization

_Importance: 5 · Confidence: 1_
