---
type: file_edit
title: Enhanced playlist track deduplication in Apple Music fix server
description: Replaced ID-only dedup with catalogId + name/artist/duration signature matching
resource: agentmemory://observation/obs_mx9h2fgd_cbd995ad7617
tags: ["deduplication", "Apple Music API catalog ID vs library ID", "batch processing", "file_edit"]
timestamp: 2026-12-04T21:04:49.597117+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 6
confidence: 1
---
# Summary

A patch replaced the playlist deduplication block in server.js. The previous version only skipped tracks whose ID was already in the playlist, which fails because Apple Music returns library IDs instead of catalog IDs for already-added tracks. The new version matches on catalog ID too and falls back to name+artist+duration signature comparison, preventing duplicate additions across runs.

## Facts
- Patch applied to /tmp/apple-music-fix/server.js via patch tool; success: true, duration 2388ms
- Old logic deduped only by track ID (t.id) against existing playlist tracks
- New logic also matches on catalogId, since Apple reports added catalog tracks under library IDs like "i.…"
- New logic falls back to name+artist+duration signature matching with 3000ms duration tolerance
- Existing tracks fetched via fetchAll from /v1/me/library/playlists/${playlistId2}/tracks?limit=100
- Batched addition preserved using ADD_BATCH chunks with 250ms delay between batches

## Concepts
- deduplication
- Apple Music API catalog ID vs library ID
- batch processing

## Files
- `/tmp/apple-music-fix/server.js`

_Importance: 6 · Confidence: 1_
