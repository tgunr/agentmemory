---
type: file_edit
title: Replaced single SRC path with SRC_CANDIDATES list in abacus_to_okf.py
description: Patch applied to /Users/davec/.hermes/scripts/abacus_to_okf.py
resource: agentmemory://observation/obs_mtj5w69r_a2b35027aa41
tags: ["file patch", "source path configuration", "data migration script", "file_edit"]
timestamp: 2026-09-01T21:10:54.395712+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 4
confidence: 1
---
# Summary

A patch edit modified the abacus_to_okf.py migration script to support multiple source directory candidates instead of a single hardcoded path. The change adds a permanent raw data location while retaining the temporary export path as a fallback, improving flexibility for data ingestion.

## Facts
- Replaced SRC = "/tmp/abacus-export/full" with SRC_CANDIDATES list containing two paths
- First candidate: ~/data/consolidated-okf/raw/abacus (permanent)
- Second candidate: /tmp/abacus-export/full (fresh re-export)
- OUT path unchanged: ~/data/consolidated-okf/incoming/abacus
- Lint status: ok

## Concepts
- file patch
- source path configuration
- data migration script

## Files
- `/Users/davec/.hermes/scripts/abacus_to_okf.py`

_Importance: 4 · Confidence: 1_
