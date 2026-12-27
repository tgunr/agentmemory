---
type: Search
title: Searched Hermes backups for binary marker; listed state snapshots
description: No matching backup files found for the target byte sequence
resource: agentmemory://observation/obs_mxxxvmv5_607c7f4aca39
tags: ["backup search", "binary marker", "state snapshot", "search"]
timestamp: 2026-12-22T00:01:54.305520+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

The code scan checked backup files for a specific binary marker and found no matches. It also listed recent Hermes state snapshots, showing only a June 16, 2026 pre-update snapshot. This helps rule out existing backups as the source of the target data.

## Facts
- Searched all files under /Users/davec/.hermes/backups, skipping files larger than 2 GB, for the byte sequence 3fb2e095bf95d625
- No HIT results were printed, so no matching backup file was found
- /Users/davec/.hermes/state-snapshots contains one snapshot directory: 20260616-162211-pre-update

## Concepts
- backup search
- binary marker
- state snapshot

## Files
- `/Users/davec/.hermes/backups`
- `/Users/davec/.hermes/state-snapshots`

_Importance: 4 · Confidence: 1_
