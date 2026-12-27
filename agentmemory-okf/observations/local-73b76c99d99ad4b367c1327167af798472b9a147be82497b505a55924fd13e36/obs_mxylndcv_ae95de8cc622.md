---
type: CommandRun
title: Searched state.db for YouTube playlist/music URLs
description: No matching messages found
resource: agentmemory://observation/obs_mxylndcv_ae95de8cc622
tags: ["sqlite", "state.db", "youtube url search", "commandrun"]
timestamp: 2026-12-22T11:07:19.519951+00:00
source: agentmemory
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
importance: 2
confidence: 1
---
# Summary

Ran a SQLite query against /home/davec/.hermes/state.db to find prior messages referencing YouTube playlist or music.youtube.com URLs. The query completed successfully but returned no matching rows.

## Facts
- Command ran sqlite3 against /home/davec/.hermes/state.db messages table
- Filter: content LIKE '%youtube.com/playlist%' OR content LIKE '%music.youtube.com%'
- Returned empty result with exit code 0
- Duration: 2021 ms

## Concepts
- sqlite
- state.db
- youtube url search

## Files
- `/home/davec/.hermes/state.db`

_Importance: 2 · Confidence: 1_
