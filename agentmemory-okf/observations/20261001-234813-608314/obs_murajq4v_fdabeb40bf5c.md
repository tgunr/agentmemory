---
type: conversation
title: DXF card spawn failure recovery and implementation notes
description: kanban_comment for task t_83cf9a23, project p_770c6748
resource: agentmemory://observation/obs_murajq4v_fdabeb40bf5c
tags: ["git worktree spawn guard", "XMP sidecar naming convention", "derived_tags persistence", "sidecar migration strategy", "kanban_comment", "conversation"]
timestamp: 2026-10-02T18:23:03.436060+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

The operator posted a recovery note explaining that card t_83cf9a23 could not spawn because its project path was not a git repository, causing the worktree-derived spawn guard to reject it. The workspace was switched to a directory at /Users/davec/Desktop/DXF/imgtagplus-fork (branch feature/classification), unblocking the card. The note also contains implementation guidance about XMP sidecar naming conventions, derived-tag persistence interactions, migration strategy for existing sidecars, baseline test results, and documentation updates needed in docs/CLASSIFICATION.md.

## Facts
- Task t_83cf9a23 failed to spawn after 4 attempts; worktree path /Users/davec/Work/spotlights/DXF/.worktrees/t_83cf9a23 is not inside a git repo
- Cause: project p_770c6748 (DXF) primary_path /Users/davec/Work/spotlights/DXF is not a git repository; dispatcher derived worktree under project path and spawn guard refused
- Fix: workspace changed from worktree to dir at /Users/davec/Desktop/DXF/imgtagplus-fork on branch feature/classification; card unblocked and back in ready
- JSON sidecars use extension convention (<name>.imgtagplus.json); XMP sidecar should be <name>.xmp (e.g. panel.png.xmp), not bare stem
- Derived-tag persistence landed in d338acd: scan writes derived_tags into JSON sidecar and feeds feedback index; XMP naming change must not alter tag_sidecar_path_for_image / xmp_sidecar_path_for_image semantics
- Migration decision needed for pre-existing <stem>.xmp files: either migrate on read with fallback then rewrite, or state they are not migrated; do not silently ignore
- Baseline: 120 tests passed via .venv/bin/python -m pytest -o addopts="" -q
- E2E fixtures at /tmp/imgtagplus-e2e/assets (panel.png/panel.svg/panel.dxf); may be removed by temp cleanup
- Update Known limitation section in docs/CLASSIFICATION.md which documents this collision as accepted

## Concepts
- git worktree spawn guard
- XMP sidecar naming convention
- derived_tags persistence
- sidecar migration strategy
- kanban_comment

## Files
- `docs/CLASSIFICATION.md`

_Importance: 5 · Confidence: 1_
