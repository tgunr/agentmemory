---
type: file_edit
title: Added batched Apple Music track posting with error isolation
description: Patch applied to /tmp/apple-music-fix/server.js
resource: agentmemory://observation/obs_mx90idk7_12741eb05a7a
tags: ["batch processing", "error isolation", "Apple Music API", "retry with backoff", "file_edit"]
timestamp: 2026-12-04T13:21:20.167646+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

A patch inserted batch-writing logic for Apple Music playlist tracks into server.js. Writes are chunked at 100 IDs, and when Apple returns a 500 for a batch (caused by a single unwritable/region-restricted/duplicate track), the code binary-splits the batch recursively to salvage the good IDs instead of failing the whole batch.

## Facts
- Tool: patch; file: /tmp/apple-music-fix/server.js (resolved: /private/tmp/apple-music-fix/server.js)
- Added ADD_BATCH = 100 constant matching Apple's 100-item track relationship cap
- Added postTracks() to POST track IDs to /v1/me/library/playlists/{id}/tracks
- Added addBatchIsolating() which recursively halves a batch on HTTP 500 to isolate unwritable IDs
- Isolation stops at depth > 8 or single-item batches; failed IDs are pushed to a failed array
- 200ms delay inserted between recursive sub-batch retries
- Patch succeeded; lint status ok; no error message

## Concepts
- batch processing
- error isolation
- Apple Music API
- retry with backoff

## Files
- `/tmp/apple-music-fix/server.js`

_Importance: 5 · Confidence: 1_
