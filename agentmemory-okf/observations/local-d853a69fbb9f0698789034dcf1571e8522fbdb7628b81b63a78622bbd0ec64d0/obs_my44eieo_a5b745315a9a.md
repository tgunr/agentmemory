---
type: CommandRun
title: Query Apple Music cloud status for Uploaded and Download Matches playlists
description: Auditing first 30 tracks of two playlists via osascript
resource: agentmemory://observation/obs_my44eieo_a5b745315a9a
tags: ["Apple Music cloud status", "osascript playlist query", "Music library audit", "commandrun"]
timestamp: 2026-12-26T07:51:09.744027+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Ran an AppleScript query against the Music app to inspect cloud status of the first 30 tracks in the "Uploaded" and "Download Matches" playlists. Both playlists show consistent cloud statuses ("uploaded" vs "matched" respectively), confirming tracks are correctly categorized by cloud state. Metadata columns were not cleanly recoverable due to comma-containing names breaking the tr/paste parsing.

## Facts
- Queried first 30 tracks of playlist "Uploaded": all have cloud status "uploaded"
- Queried first 30 tracks of playlist "Download Matches": all have cloud status "matched"
- Persistent IDs returned for both sets (5 per row, 6 rows each = 30 tracks)
- Name/artist/kind columns were collapsed by comma-splitting because metadata contains commas
- Command ran successfully with exit code 0

## Concepts
- Apple Music cloud status
- osascript playlist query
- Music library audit

## Files
- `/tmp/hermes-music`

_Importance: 4 · Confidence: 1_
