---
type: task
title: Task t_83cf9a23: Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp)
description: Blocked task — worktree path not inside a git repo
resource: agentmemory://observation/obs_murafv9n_1533f43a89b6
tags: ["XMP sidecar naming", "stem collision", "imgtagplus metadata", "sidecar convention", "task"]
timestamp: 2026-10-02T18:20:03.465211+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 7
confidence: 1
---
# Summary

The task addresses a bug where XMP sidecar files are named from the file stem only, causing collisions when multiple assets share a stem but differ in extension (e.g. panel.png, panel.svg, panel.dxf all map to panel.xmp). The fix is to include the full filename in the sidecar name, mirroring the JSON sidecar convention. The task is currently blocked because its worktree path is not inside a git repository.

## Facts
- Task id t_83cf9a23, title "Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp)"
- Found during validation of t_c971f783 (E2E run, 2026-10-02)
- imgtagplus/metadata.py names the XMP sidecar from the stem only (<stem>.xmp), causing assets with same stem but different extensions in one directory to overwrite a single shared panel.xmp (last writer wins)
- JSON tag-state sidecars are unaffected (<name>.imgtagplus.json keeps the extension)
- Proposed fix: name XMP sidecar from full filename (<name>.xmp, e.g. panel.png.xmp) or include extension in stem, matching JSON sidecar convention
- Update metadata.py, its tests, and note in docs/CLASSIFICATION.md ("Known limitation" section)
- Decide on migration for existing <stem>.xmp files if any users have them
- Acceptance: two same-stem assets in one directory each get own XMP; existing sidecar tests still pass; docs updated
- Status: blocked; workspace_kind: worktree; workspace_path: /Users/davec/Work/spotlights/DXF/.worktrees/t_83cf9a23
- last_failure_error: workspace path is not inside a git repo and does not point at a git repo root
- Parent task t_c971f783 (unsatisfied_parents: none), assigned to worker
- Spawn failed twice (runs 66, 67), then assigned to worker; claimed run 70 with spawn failure truncated

## Concepts
- XMP sidecar naming
- stem collision
- imgtagplus metadata
- sidecar convention

## Files
- `imgtagplus/metadata.py`
- `docs/CLASSIFICATION.md`

_Importance: 7 · Confidence: 1_
