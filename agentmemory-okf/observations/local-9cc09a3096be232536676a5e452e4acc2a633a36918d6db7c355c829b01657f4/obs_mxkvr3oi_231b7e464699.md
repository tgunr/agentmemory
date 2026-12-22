---
type: CommandRun
title: Xtool community API laser project search
description: POST to xcs-api.xtool.com/community/v2/web/allpage/search from /tmp/atomm
resource: agentmemory://observation/obs_mxkvr3oi_231b7e464699
tags: ["REST API search", "community project listing", "recherche communauté laser", "commandrun"]
timestamp: 2026-12-12T20:41:23.298823+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

A terminal command queried the Xtool community search API for laser-type projects on machine 96. The response returned published project data including French titles, user profiles, and engagement metrics, indicating community content discovery against xtool.com.

## Facts
- Executed curl POST to https://xcs-api.xtool.com/community/v2/web/allpage/search with type=laser, machines=[96], current=1, pageSize=2
- API returned code 0 with project list; first project id 380717 titled "Puzzle pour enfants illustré avec des éléphants et des bulles 16 pieces" by user Lapinoux30
- Response includes actionSum metrics (view 18, all others 0), status "published", mstatus "normal", cover image on storage-public.atomm.com
- Command ran in /tmp/atomm, duration 1941 ms, no error

## Concepts
- REST API search
- community project listing
- recherche communauté laser

## Files
- `/tmp/atomm`

_Importance: 4 · Confidence: 1_
