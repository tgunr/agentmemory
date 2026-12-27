---
type: CommandRun
title: Inspect grok-archive size, README, and asset manifest
description: Routine directory and content inspection
resource: agentmemory://observation/obs_mthlqmwd_26e28cb88726
tags: ["Grok archive", "AgentMemory indexing", "asset manifest", "commandrun"]
timestamp: 2026-08-31T18:58:57.512983+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 2
confidence: 1
---
# Summary

The command checked the archive footprint and previewed its README and asset manifest. It confirms the local archive is large due to assets and documents how the Grok import and AgentMemory indexing are organized.

## Facts
- `~/data/grok-archive` is 48M and `~/data/grok-archive/assets` is 47M
- README describes a full-history Grok export imported on 2026-08-31 from a source zip with 89 media files, only 21 attributable
- All 121 conversations are indexed in AgentMemory under `okf-grok-*` facets
- Asset manifest columns are asset_id, ext, bytes, status, media_post_link, created
- Manifest sample rows include orphan assets and a media_post asset with a grok.com imagine link

## Concepts
- Grok archive
- AgentMemory indexing
- asset manifest

## Files
- `/Users/davec/data/grok-archive/README.md`
- `/Users/davec/data/grok-archive/assets/manifest.csv`

_Importance: 2 · Confidence: 1_
