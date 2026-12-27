---
type: CommandRun
title: Ran Plex library diagnostic script /tmp/diag16.sh
description: Investigating duplicate/misguided albums under artist 1601 (Three Dog Night)
resource: agentmemory://observation/obs_mxz3qfno_c74b36168456
tags: ["Plex media library metadata diagnostics", "Plex GUID agents (plex://, local://, tv.plex.agents.none://)", "music library duplicate detection", "commandrun"]
timestamp: 2026-12-22T19:33:35.556771+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic shell script was executed against a Plex media library to investigate albums matching "Classic Country Golden" under artist Three Dog Night (id 1601). The script revealed one album (43140) with a non-standard tv.plex.agents.none:// guid instead of plex://, plus several duplicated Smithsonian Collection volumes, suggesting metadata/guid inconsistency worth cleaning up.

## Facts
- Executed bash /tmp/diag16.sh with 120s timeout; completed in 874ms with exit code 0 and no error
- Artist 1601 is Three Dog Night with 1574 albums; 624 use plex:// guid, 116 use local://, 1 uses tv.plex.agents.none://
- Album 43140 "Classic Country Golden 50's Vol 1" (year 1997) has non-standard guid tv.plex.agents.none://43140 and media_item_count 0
- Multiple "Classic Country Music: A Smithsonian Collection" volumes appear duplicated across ids 12527/257410, 14081/257456, 257431/257479
- Taggings: album 43140 has Thumb and mbid://054ff855-e7ea-4c4b-9267-fc72c9ef6a8e; album 22960 has Country genre tagging

## Concepts
- Plex media library metadata diagnostics
- Plex GUID agents (plex://, local://, tv.plex.agents.none://)
- music library duplicate detection

## Files
- `/tmp/diag16.sh`

_Importance: 5 · Confidence: 1_
