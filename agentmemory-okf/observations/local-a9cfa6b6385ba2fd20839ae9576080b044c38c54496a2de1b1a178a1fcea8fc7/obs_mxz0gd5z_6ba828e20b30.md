---
type: CommandRun
title: Plex API single-track album mismatch: API returns 0 leafCount=1 albums vs 1334 in DB
description: Comparison of /tmp/plex_albums_all.xml against /tmp/single_track_albums.tsv
resource: agentmemory://observation/obs_mxz0gd5z_6ba828e20b30
tags: ["Plex API", "leafCount", "single-track album detection", "commandrun"]
timestamp: 2026-12-22T18:01:46.919230+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script compared Plex API XML album data against a database TSV of single-track albums. The API returned 4794 album entries but none with leafCount=1, while the database contains 1334 single-track albums. All 1334 DB albums are missing from the API results, indicating the Plex API response does not include leafCount attributes or single-track albums are not surfaced through this API endpoint.

## Facts
- Total album entries in Plex API XML: 4794
- API albums with leafCount=1: 0
- Single-track albums in DB TSV: 1334
- Albums only in DB (not in API): 1334
- Albums only in API (not in DB): 0
- Script executed in 0.24 seconds, exit code 0

## Concepts
- Plex API
- leafCount
- single-track album detection

## Files
- `/tmp/plex_albums_all.xml`
- `/tmp/single_track_albums.tsv`

_Importance: 5 · Confidence: 1_
