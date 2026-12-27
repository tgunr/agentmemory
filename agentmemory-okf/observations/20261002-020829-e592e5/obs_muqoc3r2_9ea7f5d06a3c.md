---
type: CommandRun
title: Post-migration verification of profile/project/session consolidation
description: Verified migrated projects, sessions, board, routing, and retired profiles
resource: agentmemory://observation/obs_muqoc3r2_9ea7f5d06a3c
tags: ["profile migration", "project consolidation", "sqlite verification", "kanban board", "commandrun"]
timestamp: 2026-10-02T08:01:16.284241+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 6
confidence: 1
---
# Summary

Verification ran after consolidating projects/sessions into the cc and default profiles. Most checks pass: retired profiles gone, turboquant absent from routing, root count matches, migrated sessions and board present. One discrepancy: cc project count is 22 vs expected 23, suggesting one project may have been skipped, deduplicated, or the pre-migration baseline was 20 rather than 21. This should be investigated to confirm whether a shop project was lost.

## Facts
- cc profile projects now include shop_3d-prints (/Volumes/projects/3D) and shop_3d-prints-sharpwheel (/Volumes/projects/3D/SharpWheel)
- root (default) profile projects now include personal_recipies (/Users/davec/Documents/Recipes) and personal_banking (/Users/davec/Documents/Finance/USAA)
- cc project count is 22 (expected 23 = 21 + 2) — one short of expectation
- root project count is 13 (expected 13 = 11 + 2) — matches expectation
- Sessions directory contains 655 files total; two named migrated session dumps (request_dump_20260630_... and request_dump_eeb930641865_...) are present
- Default kanban board exists with slug "default", project_id p_770c6748, not archived
- No "turboquant" appears in active routing (model/provider/base_url) across config.yaml or profile configs — clean
- Retired profiles personal, shop, and ranch are all removed from ~/.hermes/profiles/

## Concepts
- profile migration
- project consolidation
- sqlite verification
- kanban board

## Files
- `~/.hermes/profiles/cc/projects.db`
- `~/.hermes/projects.db`
- `~/.hermes/kanban/boards/default/board.json`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
