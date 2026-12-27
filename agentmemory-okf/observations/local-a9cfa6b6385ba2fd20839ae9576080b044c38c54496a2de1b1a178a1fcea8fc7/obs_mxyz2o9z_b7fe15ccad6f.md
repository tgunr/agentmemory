---
type: CommandRun
title: Fetch Tommy T. album discography from iTunes API
description: curl lookup for artist ID 1893245704 returned 27 singles
resource: agentmemory://observation/obs_mxyz2o9z_b7fe15ccad6f
tags: ["iTunes Lookup API", "curl", "JSON parsing", "music metadata retrieval", "Apple Music API", "commandrun"]
timestamp: 2026-12-22T17:23:08.519758+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A terminal command used curl to query the iTunes Lookup API for artist ID 1893245704 and piped the JSON through python3 -c to print album metadata. The response listed 27 singles by Tommy T. released between April and December 2026. The inline script execution triggered a safety flag but was auto-approved via a previously saved user preference.

## Facts
- Queried https://itunes.apple.com/lookup?id=1893245704&entity=album&limit=200 via curl from /tmp
- API returned resultCount 27; all entries are singles (wrapperType: collection, trackCount: 1) by artist Tommy T.
- Release dates range from 2026-04-14 to 2026-12-03; notable collection IDs include 1893245783, 6819177032, 6842236282
- JSON output was parsed inline with python3 -c; command duration 485 ms, exit code 0, no error
- Command was flagged for script execution via -c flag and auto-approved under a saved user 'always' approval

## Concepts
- iTunes Lookup API
- curl
- JSON parsing
- music metadata retrieval
- Apple Music API

## Files
- `/tmp`

_Importance: 3 · Confidence: 1_
