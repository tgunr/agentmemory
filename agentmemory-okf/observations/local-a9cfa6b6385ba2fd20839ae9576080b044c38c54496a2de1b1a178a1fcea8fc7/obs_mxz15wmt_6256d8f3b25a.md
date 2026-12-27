---
type: CommandRun
title: Checked Three Dog Night music file tags via shell script
description: Ran /tmp/check_tdn_tags.sh to inspect m4a metadata
resource: agentmemory://observation/obs_mxz15wmt_6256d8f3b25a
tags: ["audio metadata tagging", "m4a file tags", "music library audit", "commandrun"]
timestamp: 2026-12-22T18:21:38.549229+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

Ran a shell script to audit ID3-style tags on Three Dog Night m4a files. The script successfully read 12 tracks from the 1972 compilation "Thier Greatest Hits," confirming consistent artist, album, date, and track metadata across all files. No modifications were made; this was a read-only verification.

## Facts
- Command executed: bash /tmp/check_tdn_tags.sh with 120s timeout
- Exit code 0, no error, duration 2707ms
- 12 m4a files inspected under /alpha/media/music/Three Dog Night/Thier Greatest Hits/
- All tracks share artist=Three Dog Night, album=Thier Greatest Hits, date=1972
- Tracks numbered 1/14 through 12/14, including Joy To The World, One, Shambala, Black And White
- Album name appears misspelled as "Thier" instead of "Their"

## Concepts
- audio metadata tagging
- m4a file tags
- music library audit

## Files
- `/tmp/check_tdn_tags.sh`
- `/alpha/media/music/Three Dog Night/Thier Greatest Hits/`

_Importance: 3 · Confidence: 1_
