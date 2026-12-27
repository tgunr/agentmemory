---
type: task
title: Fix XMP sidecar stem collision for same-stem assets
description: Kanban task created from E2E validation of t_c971f783
resource: agentmemory://observation/obs_muqlrmw6_5c55effb14ac
tags: ["XMP sidecar naming collision", "file stem vs full filename", "kanban task tracking", "task"]
timestamp: 2026-10-02T06:49:22.084194+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 6
confidence: 1
---
# Summary

A kanban task was created to fix an XMP sidecar naming collision discovered during E2E validation. The bug causes assets sharing a stem but with different extensions (panel.png, panel.svg, panel.dxf) to write to the same panel.xmp file. The fix involves changing metadata.py to use the full filename for XMP sidecars, updating tests, and documenting the change.

## Facts
- Bug: imgtagplus/metadata.py names XMP sidecar from stem only (<stem>.xmp), so panel.png/panel.svg/panel.dxf overwrite a single panel.xmp — last writer wins
- JSON tag-state sidecars are unaffected (<name>.imgtagplus.json keeps extension)
- Proposed fix: name XMP sidecar from full filename (<name>.xmp, e.g. panel.png.xmp) or include extension in stem, matching JSON convention
- Task created: t_83cf9a23, status todo, gated by t_c971f783, workspace /Users/davec/Work/spotlights/DXF/.worktrees/t_83cf9a23
- Acceptance: two same-stem assets each get own XMP; existing sidecar tests pass; docs/CLASSIFICATION.md "Known limitation" updated; migration decision for existing <stem>.xmp files needed

## Concepts
- XMP sidecar naming collision
- file stem vs full filename
- kanban task tracking

## Files
- `imgtagplus/metadata.py`
- `docs/CLASSIFICATION.md`
- `/Users/davec/Work/spotlights/DXF/.worktrees/t_83cf9a23`

_Importance: 6 · Confidence: 1_
