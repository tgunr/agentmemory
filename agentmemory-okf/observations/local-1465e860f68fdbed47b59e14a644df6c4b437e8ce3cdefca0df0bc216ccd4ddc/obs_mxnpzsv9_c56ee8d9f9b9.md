---
type: discovery
title: Kanban Task: Exclude Gray tagged DXF files
description: Viewing task details for t_bb277a4f
resource: agentmemory://observation/obs_mxnpzsv9_c56ee8d9f9b9
tags: ["Finder tags", "DXF file processing", "manifest/render pipeline", "file filtering", "discovery"]
timestamp: 2026-12-14T20:23:30.021754+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 7
confidence: 1
---
# Summary

Retrieved details for a specific Kanban task regarding file filtering in a gallery. The task requires integrating macOS Finder tag detection into the design gallery and manifest generation pipeline.

## Facts
- Task ID: t_bb277a4f
- Goal: Exclude DXF files with Finder "Gray" tags from the designs gallery and manifest/render pipeline.
- Target file: /Volumes/alpha/sites/cc/designs/index.php
- Reference logic: imgtagplus fork at /Users/davec/Desktop/DXF/imgtagplus-fork handles tag reading/persistence.
- Exclusion must apply to: category counts, thumbnails, design grid, panelrender timer, and manifest.json.

## Concepts
- Finder tags
- DXF file processing
- manifest/render pipeline
- file filtering

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `/Users/davec/.hermes/kanban/workspaces/t_bb277a4f`

_Importance: 7 · Confidence: 1_
