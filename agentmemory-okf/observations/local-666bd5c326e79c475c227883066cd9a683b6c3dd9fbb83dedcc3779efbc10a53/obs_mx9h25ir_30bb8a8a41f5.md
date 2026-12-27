---
type: CommandRun
title: Locate track deduplication logic in server.js
description: Grep for existingIds and fresh track filtering lines
resource: agentmemory://observation/obs_mx9h25ir_30bb8a8a41f5
tags: ["deduplication", "Set", "track filtering", "commandrun"]
timestamp: 2026-12-04T21:04:36.723629+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 3
confidence: 0.9
---
# Summary

A terminal grep located the track deduplication logic in server.js. Existing track IDs are collected into a Set, then incoming tracks are filtered to only those IDs not already present, with results deduplicated via a Set spread into an array.

## Facts
- Line 246: existingIds = new Set(cur.map(t => t.id));
- Line 251: const fresh = [...new Set(tracks.filter(t => t.id && !existingIds.has(t.id)).map(t => t.id))];

## Concepts
- deduplication
- Set
- track filtering

## Files
- `server.js`

_Importance: 3 · Confidence: 0.9_
