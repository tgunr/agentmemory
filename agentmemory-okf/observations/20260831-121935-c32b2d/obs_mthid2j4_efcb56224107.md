---
type: Observation
title: Matched zip asset IDs to Grok export media posts
description: Python inspection of a downloaded asset zip against prod-grok-backend.json conversation/media data
resource: agentmemory://observation/obs_mthid2j4_efcb56224107
tags: ["asset server export zip", "media posts ID matching", "Python zipfile and JSON inspection", "Grok export data", "observation"]
timestamp: 2026-08-31T17:24:25.741634+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

A diagnostic script compared asset IDs from a downloaded zip export against IDs in a local Grok backend JSON dump. Only 17 of 89 assets align with media_post entries, and all matches are images; response records and video/media files account for the rest. This suggests the asset export and the backend media store are largely disjoint, which matters for reconstructing which exported media actually has downloadable files.

## Facts
- Asset zip: /Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip; JSON: /tmp/grok-export-inspect/prod-grok-backend.json
- 89 unique asset IDs extracted via regex prod-mc-asset-server//([0-9a-f-]{36})/content from zip namelist
- 0 of those asset IDs match any response _id; 17 match media_post id; 17 total matched either; 72 matched neither
- media_posts breakdown: 89 total — 49 image (no file), 23 video (no file), 17 image (with file)
- Script set m["has_file"] = m["id"] in asset_ids and counted by (media_type, has_file)

## Concepts
- asset server export zip
- media posts ID matching
- Python zipfile and JSON inspection
- Grok export data

## Files
- `/Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip`
- `/tmp/grok-export-inspect/prod-grok-backend.json`

_Importance: 4 · Confidence: 1_
