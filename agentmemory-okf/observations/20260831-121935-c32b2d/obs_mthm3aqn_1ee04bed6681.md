---
type: file_write
title: Wrote Grok merge verification script v2
description: /tmp/grok-verify2.py — final verification with fixed formats
resource: agentmemory://observation/obs_mthm3aqn_1ee04bed6681
tags: ["Grok merge verification", "OKF bundle tagging", "agentmemory facets", "file_write"]
timestamp: 2026-08-31T19:08:48.283430+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

A verification script was written to validate the Grok conversation merge across six checkpoints: tagged OKF bundle docs, agent-memory facets, project knowledge directories, archive completeness, import manifest, and a cross-profile search. It fixes format issues from an earlier version.

## Facts
- Script checks 6 areas: OKF bundle tagging, AM facet-get on a grok memory, project knowledge dirs (leveler, carltoncrafted, cooking→recipes), archive counts, import manifest, cross-profile AM search
- Reads AGENTMEMORY_SECRET from ~/.agentmemory/.env; uses localhost:3111/agentmemory API
- Verifies OKF bundle docs match pattern grok__*.md with tags ["conversation","grok","{bucket}"]
- Checks project knowledge dirs at /Volumes/projects/Epoxy/projects/self-leveling-bed/grok-knowledge, /Volumes/projects/CarltonCrafted/grok-knowledge, ~/Documents/Recipes/grok-knowledge
- Archive path ~/data/grok-archive with per-bucket subdirs and assets/
- Manifest at ~/data/consolidated-okf/import-manifest.json with grok.imported_ids and imported_at
- Runs am.py search "Bellofram rolling diaphragm" for cross-profile check

## Concepts
- Grok merge verification
- OKF bundle tagging
- agentmemory facets

## Files
- `/tmp/grok-verify2.py`

_Importance: 4 · Confidence: 1_
