---
type: CommandRun
title: Checked Music track export progress and bulk AppleScript timing
description: Export file is empty; 500-track property fetches are fast
resource: agentmemory://observation/obs_my43h95q_e72abf11173b
tags: ["AppleScript", "Music app automation", "bulk property fetching", "commandrun"]
timestamp: 2026-12-26T07:25:18.110965+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

The export target file has not yet been populated. Bulk AppleScript property reads from the Music library are fast, suggesting the main export can likely use chunked 500-track requests efficiently.

## Facts
- /tmp/hermes-music/tracks.tsv exists but is empty with 0 lines
- Fetching cloud status for tracks 1 through 500 took 0.135 seconds
- Fetching names for tracks 1 through 500 took 0.139 seconds

## Concepts
- AppleScript
- Music app automation
- bulk property fetching

## Files
- `/tmp/hermes-music/tracks.tsv`

_Importance: 4 · Confidence: 1_
