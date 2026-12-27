---
type: Error
title: Terminal command blocked: dangerous delete in root path
description: Single-query run cannot approve dangerous commands
resource: agentmemory://observation/obs_mxyllyim_306e1e8f6b79
tags: ["safety approval", "single-query mode", "dangerous command block", "error"]
timestamp: 2026-12-22T11:06:13.630586+00:00
source: agentmemory
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
importance: 3
confidence: 1
---
# Summary

A combined terminal command was blocked by the safety filter because it included an rm operation. The intent was to verify write access to a media directory, inspect the yt-dlp binary, and check uv tooling. The block occurred because single-query mode has no interactive user approval. An alternative approach avoiding rm is needed.

## Facts
- Command attempted mkdir, touch, ls, rm, and echo checks on /Volumes/alpha/media/newmusic
- Command also checked /home/davec/.local/bin/yt-dlp and uv python/tools
- Blocked due to rm operation flagged as dangerous in root path
- Runs in single-query mode (-q) have no user present to approve dangerous commands
- Config option approvals.single_query_mode: approve would allow such commands

## Concepts
- safety approval
- single-query mode
- dangerous command block

## Files
- `/Volumes/alpha/media/newmusic`
- `/home/davec/.local/bin/yt-dlp`

_Importance: 3 · Confidence: 1_
