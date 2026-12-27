---
type: CommandRun
title: Fetch persistent IDs for first 2000 tracks in "Download Matches" playlist
description: AppleScript query against macOS Music app
resource: agentmemory://observation/obs_my457ida_f7c30f20e0ac
tags: ["AppleScript", "macOS Music app", "persistent ID", "playlist track enumeration", "commandrun"]
timestamp: 2026-12-26T08:13:42.718611+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Ran an osascript command to fetch persistent IDs for the first 2000 tracks of the "Download Matches" playlist in macOS Music. The query succeeded quickly and returned ~36KB of data, indicating the playlist has at least 2000 tracks with persistent IDs available for matching/syncing purposes.

## Facts
- Command retrieved persistent IDs of tracks 1 thru 2000 from playlist "Download Matches" in the Music app
- Output size: 35999 bytes
- Completed in 0.214s real time with exit code 0
- Executed in /tmp/hermes-music working directory

## Concepts
- AppleScript
- macOS Music app
- persistent ID
- playlist track enumeration

_Importance: 4 · Confidence: 1_
