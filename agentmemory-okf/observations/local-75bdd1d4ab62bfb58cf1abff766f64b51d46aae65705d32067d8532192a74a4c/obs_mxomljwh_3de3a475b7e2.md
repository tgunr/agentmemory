---
type: file_edit
title: Update service-debugging knowledge base
description: Adding macOS iCloud-evicted git repo hang diagnosis and fix
resource: agentmemory://observation/obs_mxomljwh_3de3a475b7e2
tags: ["macOS iCloud eviction", "dataless git repo", "brctl download", "index.lock", "file system deadlock", "file_edit"]
timestamp: 2026-12-15T11:36:12.545215+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 3
confidence: 1
---
# Summary

The service-debugging knowledge base was updated to include a specific case regarding macOS file system behavior with iCloud-evicted files. This provides a documented pattern for debugging hangs in git repositories where the working tree is dataless.

## Facts
- Added documentation for macOS app hangs when opening iCloud-evicted (dataless) git repositories.
- Diagnosis involves checking blocks=0, using `ls -lO`, and identifying EDEADLK replica issues.
- Fix involves `brctl download` per-file batches, removing stale index.lock, and refreshing the index.

## Concepts
- macOS iCloud eviction
- dataless git repo
- brctl download
- index.lock
- file system deadlock

_Importance: 3 · Confidence: 1_
