---
type: CommandRun
title: Analyze Apple Music library XML for duplicate matched/purchased tracks
description: Parsed /tmp/hermes-music/library_export.xml with plistlib
resource: agentmemory://observation/obs_my43rmll_8693fbffa07a
tags: ["Apple Music library XML", "track deduplication", "matched and purchased tracks", "commandrun"]
timestamp: 2026-12-26T07:33:22.089288+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

The command parsed the exported Apple Music library and found substantial duplicate artist/title entries among matched and purchased tracks. It also summarized track status distribution and total matched/purchased storage, indicating cleanup opportunities for duplicate library items.

## Facts
- Matched or purchased tracks: 16,580 across 15,582 unique artist/title keys
- Duplicate keys: 859, with 998 extra copies
- Matched/purchased total size: 94.77 GB
- Matched/purchased kinds: AAC audio file 15,567; MPEG-4 audio file 518; Purchased AAC audio file 466; MPEG audio file 26; Purchased MPEG-4 video file 3
- Library status counts: Uploaded/Other 19,938; Matched 16,112; Subscription 5,587; Purchased 468; LocalFile 3

## Concepts
- Apple Music library XML
- track deduplication
- matched and purchased tracks

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 5 · Confidence: 1_
