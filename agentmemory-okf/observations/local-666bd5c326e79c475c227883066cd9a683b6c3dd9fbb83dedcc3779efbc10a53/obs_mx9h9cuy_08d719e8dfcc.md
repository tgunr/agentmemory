---
type: file_edit
title: Patched apple-music dedup guidance to catalog identity
description: references/apple-music.md (skill api-access)
resource: agentmemory://observation/obs_mx9h9cuy_08d719e8dfcc
tags: ["Apple Music catalog identity dedup", "playParams.catalogId", "library-songs id rewrite", "file_edit"]
timestamp: 2026-12-04T21:10:12.826925+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 7
confidence: 1
---
# Summary

Updated the api-access skill reference to correct the dedup strategy for Apple Music playlists. Because Apple stores catalog tracks under library ids, id-only comparison fails and re-runs duplicate entries; the new guidance keys on catalog identity fields plus a fuzzy name/artist/duration fallback.

## Facts
- Patched references/apple-music.md via skill_manage (action: patch, success)
- Replaced "dedupe by id" with catalog-identity dedup guidance
- Apple rewrites catalog tracks to library-songs entries with id i.XXXX; catalog identity lives in playParams.catalogId (also songId/itemId)
- Comparing t.id against catalog ids never matches, causing duplicate appends on re-runs
- Build existing set from [t.id, pp.catalogId, pp.songId, pp.itemId]; use normalized name+artist+duration (±3s) as last resort for same recording under different release id
- Collapse repeats within the request too; local/uploaded items have only library id, so never drop id from key set

## Concepts
- Apple Music catalog identity dedup
- playParams.catalogId
- library-songs id rewrite

## Files
- `references/apple-music.md`

_Importance: 7 · Confidence: 1_
