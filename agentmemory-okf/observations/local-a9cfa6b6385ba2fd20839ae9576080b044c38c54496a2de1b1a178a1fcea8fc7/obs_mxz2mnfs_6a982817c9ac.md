---
type: CommandRun
title: Inspected Plex artist 1601 (Three Dog Night) album count
description: bash /tmp/inspect_artist1601.sh found 741 albums and a duplicate artist entry
resource: agentmemory://observation/obs_mxz2mnfs_6a982817c9ac
tags: ["Plex music library", "artist deduplication", "GUID prefix", "metadata agent", "commandrun"]
timestamp: 2026-12-22T19:02:39.400119+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic script inspected Plex music library artist 1601 (Three Dog Night), revealing 741 albums spread across local, plex, and none agent sources. A duplicate artist entry (1573) also exists for Three Dog Night with only 2 albums, indicating possible artist splitting or metadata duplication in the library.

## Facts
- Command: bash /tmp/inspect_artist1601.sh, exit ok, duration 523ms
- Artist 1601: Three Dog Night, GUID plex://artist/5d07bbfc403c6402904a5ec9, 741 albums
- Album GUID prefixes under 1601: local 116, plex 624, tv.plex.agents.none 1
- Duplicate artist 1573: Three Dog Night, GUID plex://artist/5d07bc02403c6402904aa1b1, 2 albums
- Albums under 1573: "Thier Greatest Hits" (14 tracks), "The Complete Hit Singles" (11 tracks)
- Top artists by album count: Three Dog Night 741, U2 41, Glen Campbell 36, The Beatles 36, Chet Atkins 34

## Concepts
- Plex music library
- artist deduplication
- GUID prefix
- metadata agent

## Files
- `/tmp/inspect_artist1601.sh`

_Importance: 5 · Confidence: 1_
